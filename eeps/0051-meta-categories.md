---
EEP: 0051
Title: meta.categories and meta.keywords for a browsable software catalog
Author: Jonathan Ringer
Status: Draft
Type: Standards Track
Topic: Packaging
Created: 2026-12-25
---

# Motivation

Ekapkgs has over 7,400 packages in a flat `pkgs/<name>` layout. That is enough
software that "what web browsers can I install?" or "show me audio editors"
are reasonable questions, but nothing in the package set can answer them. The
only discovery tool is substring search over `pname` and `meta.description`
(`ekapkgs search packages`). That works when you already know what you are
looking for, and fails when you are browsing.

Nixpkgs used to have an accidental taxonomy: the `pkgs/applications/audio`,
`pkgs/applications/networking/browsers`, `pkgs/games` directory tree. It was
inconsistent, forced each package into exactly one place, and was not
queryable without a checkout. RFC 140 (`pkgs/by-name`) removed it and named
"the existing categorization of packages gets lost" as an accepted drawback,
deferring to a future `meta` attribute. Ekapkgs inherited the flat layout, so
it has no categorization at all.

Every software catalog people actually use (GNOME Software, KDE Discover,
Flathub, the Snap Store, the Apple and Microsoft stores) is browsable by
category. This proposal adds the metadata needed for Ekala to offer the same
experience through `ekapkgs search` and any future graphical catalog:

- `meta.categories`: an ordered list of values from a controlled vocabulary,
  `lib.categories`, describing what the software is *for*.
- `meta.keywords`: a freeform list of search terms.

The design is deliberately narrow. It is driven by one concrete consumer (the
catalog), it ships a complete initial vocabulary instead of deferring it, and
it is optional with non-blocking CI checks so it does not add friction to
contributions. Each of these choices answers a specific failure mode observed
in prior attempts (see [Prior art](#prior-art)).

# Design goals

1. **Purpose-driven, not a taxonomy of everything.** Categories describe what
   end-user software is for. They do not describe how it is built, what
   language it is written in, what toolkit it uses, its license, or whether
   it is a library. Those concerns either already live elsewhere in `meta` or
   are out of scope.

2. **Controlled vocabulary, checked at evaluation time.** Every registry that
   allows freeform categories ends up with unusable data (Hackage has 1,257
   distinct categories across ~20k packages, 663 of them used exactly once).
   Every registry that keeps clean data rejects unknown values (crates.io,
   PyPI, FreeBSD ports, pkgsrc). Because the vocabulary and the packages live
   in the same evaluation, Ekala can reject unknown values without the
   deployment lag those registries suffer.

3. **Interoperable with the freedesktop.org ecosystem.** The freedesktop
   Desktop Menu Specification is the only cross-distribution category
   vocabulary in existence, and it is what `.desktop` files, AppStream, GNOME
   Software, KDE Discover and Flathub all consume. Every Ekala category that
   has a freedesktop equivalent records it, so values can be exported to and
   checked against desktop files without loss.

4. **Small enough to learn.** Debian's Debtags (31 facets, ~600 tags) was
   retired in 2023 partly because maintainers could not be expected to learn
   it. The vocabulary here is two levels deep in almost all cases, and a
   packager normally writes one or two entries.

5. **Optional, cheap, and safe to change.** No package is ever blocked on
   categorization. Category-only changes cause no rebuilds. Validation is an
   attribute lookup, gated behind `config.checkMeta` like the rest of
   `check-meta.nix`.

# Specification

## `lib.categories`

A new file in nix-lib, `categories.nix`, exposed as `lib.categories`
alongside `lib.licenses` and `lib.sourceTypes`. It is an attribute set whose
values are category records. Like licenses, the attribute name is injected as
`shortName` so it survives JSON serialization.

```nix
{ lib }:
let
  mkCategory =
    shortName:
    {
      name,                 # Human-readable display name
      description,          # One sentence; doubles as the membership test
      parent ? null,        # shortName of the parent category, or null for top-level
      xdg ? null,           # freedesktop.org category name, or null if Ekala-only
      deprecated ? false,
      replacedBy ? null,    # shortName to migrate to, when deprecated
    }:
    {
      inherit shortName name description parent xdg deprecated replacedBy;
    };
in
lib.mapAttrs mkCategory {
  network = {
    name = "Network";
    description = "Software for communicating over or accessing a network.";
    xdg = "Network";
  };

  webBrowser = {
    name = "Web Browser";
    description = "Software whose primary purpose is browsing the World Wide Web.";
    parent = "network";
    xdg = "WebBrowser";
  };

  # ...
}
```

`parent` is a string, not a reference to another record. This keeps
serialized `meta` flat and avoids nesting the whole ancestor chain into every
package's JSON.

`lib.categories` contains *only* category records. Helper functions live in
`lib.meta` (see [Helpers](#helpers)), so a membership check can be a simple
attribute lookup.

## `meta.categories`

```nix
meta.categories = with lib.categories; [ webBrowser ];
```

- **Type:** a list of `lib.categories` records. Strings are not accepted.
  Nixpkgs still carries a `TODO: disallow str licenses` because it allowed
  strings for licenses; we avoid repeating that.
- **Ordered; the first entry is the primary category.** Catalogs that need to
  show a package in a single place (one icon, one section heading) use the
  primary category. Every entry is used for filtering. This follows Flathub,
  the Snap Store (`primary_category`), the Apple and Microsoft stores, and
  RFC 146.
- **At most 3 entries.** The Snap Store allows 2, the Apple and Microsoft
  stores allow a primary plus one secondary, and crates.io allows 5. Because
  parents are implied (below), 3 explicit entries is ample: a music player is
  `[ audio player ]`, a terminal IRC client is `[ ircClient ]`.
- **List the most specific categories that clearly apply; parents are
  implied.** Writing `[ webBrowser ]` places the package in both `webBrowser`
  and `network`. Listing a category together with one of its own ancestors is
  redundant and flagged by CI (it is not an evaluation error).
- **Optional.** An empty or absent list means "uncategorized". Libraries,
  build tooling, and other packages that are not end-user software should
  normally leave it unset.

### Type checking

`stdenv/generic/meta-types.nix` gains a `category` type, and `check-meta.nix`
gains a `categories` field:

```nix
category = {
  name = "category";
  verify = v: isAttrs v && v ? shortName && lib.categories ? ${v.shortName};
};

# in metaType's record:
categories = boundedListOf 3 category;  # new combinator: listOf plus a length check
keywords = listOf str;
```

Verification is one `isAttrs` and one attribute lookup per element, not a
structural comparison against every vocabulary entry. That addresses the
evaluation-cost concern raised in the nixpkgs implementation of RFC 146,
which proposed checking with `enum` (`elem` over ~500 attrsets). Like all of
`check-meta.nix`, it only runs when `config.checkMeta = true`, which CI
enables.

In practice most mistakes never reach the type check:
`lib.categories.webBrowsr` is a missing-attribute error at the point of use,
and Nix suggests the closest name.

## The v1 vocabulary

The vocabulary is derived from the freedesktop.org menu-spec category
registry (main and additional categories, as of the 2026-02 `HealthFitness`
addition). Three changes adapt it for a package set dominated by CLI and
server software:

1. **Non-topical freedesktop categories are excluded.** These are toolkit and
   desktop-environment tags (`GTK`, `Qt`, `KDE`, `GNOME`, `XFCE`, `DDE`,
   `LXQt`, `COSMIC`, `Motif`, `Java`), `Core`, `ConsoleOnly`, `Adult`, and the
   reserved categories (`Screensaver`, `TrayIcon`, `Applet`, `Shell`).
   AppStream and Flathub already filter most of them as noise. Toolkit names
   are useful search terms and belong in `meta.keywords`.
2. **Every non-top-level category has exactly one parent.** Freedesktop lets
   some additional categories relate to more than one main category (e.g.
   `Email → Office | Network`). Ekala picks one canonical parent per category
   so that expansion is deterministic. A packager who wants the other main
   category lists it explicitly.
3. **Ekala-only categories (marked `*`, `xdg = null`) fill gaps** freedesktop
   does not cover: servers and daemons, shells, language toolchains,
   virtualization, infrastructure tooling and security tooling.

**Naming rule:** a freedesktop-derived attribute name is the lowerCamelCase
form of its freedesktop name, with a leading acronym fully lowercased:

- `WebBrowser` → `webBrowser`, `AudioVideo` → `audioVideo`
- `IDE` → `ide`, `GUIDesigner` → `guiDesigner`, `IRCClient` → `ircClient`,
  `OCR` → `ocr`, `PDA` → `pda`, `TV` → `tv`, `P2P` → `p2p`

The two names that begin with a digit are rewritten so they don't need
quoting: `2DGraphics` → `graphics2D`, `3DGraphics` → `graphics3D`.

| Top-level | Subcategories |
|---|---|
| `audioVideo` | `audio` (→ `midi`, `mixer`, `sequencer`, `tuner`), `video` (→ `tv`), `audioVideoEditing`, `player`, `recorder`, `discBurning`, `music` |
| `development` | `building`, `debugger`, `ide`, `guiDesigner`, `profiling`, `revisionControl`, `translation`, `database`, `webDevelopment`, `documentation`, `compiler`\*, `interpreter`\*, `languageServer`\*, `linter`\* |
| `education` | `art`, `construction`, `languages`, `economy`, `geography`, `history`, `humanities`, `literature`, `spirituality`, `sports` |
| `game` | `actionGame`, `adventureGame`, `arcadeGame`, `boardGame`, `blocksGame`, `cardGame`, `kidsGame`, `logicGame`, `rolePlaying`, `shooter`, `simulation`, `sportsGame`, `strategyGame`, `emulator`, `launcherStore`, `gameTool`, `amusement` |
| `graphics` | `graphics2D` (→ `vectorGraphics`, `rasterGraphics`), `graphics3D`, `scanning` (→ `ocr`), `photography`, `publishing`, `viewer` |
| `healthFitness` | `exercise`, `medication`, `mindfulness`, `nutrition`, `careProvider`, `sleep` |
| `network` | `webBrowser`, `email`, `chat`, `instantMessaging`, `ircClient`, `feed`, `news`, `fileTransfer`, `p2p`, `remoteAccess`, `telephony`, `videoConference`, `dialup`, `hamRadio`, `vpn`\*, `networkTools`\* |
| `office` | `calendar`, `contactManagement`, `chart`, `finance`, `flowChart`, `pda`, `presentation`, `spreadsheet`, `wordProcessor`, `dictionary`, `projectManagement` |
| `science` | `artificialIntelligence`, `astronomy`, `biology`, `chemistry`, `computerScience` (→ `parallelComputing`), `dataVisualization`, `electricity`, `electronics`, `engineering`, `geology`, `geoscience`, `imageProcessing`, `math` (→ `numericalAnalysis`), `medicalSoftware`, `physics`, `robotics` |
| `settings` | `desktopSettings`, `hardwareSettings` (→ `printing`) |
| `system` | `terminalEmulator`, `filesystem`, `monitor`, `packageManager`, `security` (→ `passwordManager`\*, `cryptography`\*), `commandShell`\*, `virtualization`\*, `infrastructure`\* |
| `utility` | `textEditor`, `textTools`, `archiving` (→ `compression`), `calculator`, `clock`, `fileTools` (→ `fileManager`), `accessibility`, `maps`, `telephonyTools` |
| `server`\* | `webServer`\*, `proxyServer`\*, `databaseServer`\*, `mailServer`\*, `dnsServer`\*, `fileServer`\*, `mediaServer`\*, `gameServer`\* |

That is 158 categories (13 top-level, 145 below them): 138 derived from
freedesktop (all 14 main categories and 124 of its 137 additional
categories) and 20 Ekala-only. No category is more than two levels below a
top-level category.

Two placement decisions deserve a note:

- `audio` and `video` are main categories in freedesktop, but there they must
  always be accompanied by `AudioVideo`. Modelling them as children of
  `audioVideo` makes that rule automatic.
- `packageManager` and `security` move from freedesktop's `Settings` to
  `system`, which better matches CLI tools like `nmap`, `age` or `nix`
  wrappers. The `xdg` field still exports the correct freedesktop names.

`commandShell` is named to avoid the reserved freedesktop `Shell` category,
which means a *desktop* shell. Descriptions for every entry are part of the
implementation; each must be phrased so it works as a yes/no membership test.

## `meta.keywords`

```nix
meta.keywords = [ "gtk" "markdown" "notes" ];
```

- **Type:** list of strings. Freeform and optional.
- **Purpose:** search synonyms and terms that are not topical categories
  (toolkit, file formats, protocols, alternative names). It also gives
  toolkit and desktop-environment tags somewhere to go so they stay out of
  categories.
- **Convention:** lowercase, hyphen-separated, at most 10 entries. CI lints
  these conventions; they are not evaluation errors.
- **Not a filter.** Keywords feed full-text search only. Catalogs must not
  present keywords as browsable facets. Every system that tried freeform tags
  as a browsing mechanism ended up with synonyms and singletons (crates.io has
  58 top-level categories against ~67,000 distinct keywords).

## Helpers

Added to nix-lib's `lib.meta`:

```nix
# Explicit categories plus all ancestors, deduplicated, primary first.
lib.meta.expandCategories :: [category] -> [category]

# freedesktop Categories= strings for the expanded set, main categories first,
# omitting Ekala-only (xdg = null) entries.
lib.meta.categoriesToXdg :: [category] -> [string]

# Reverse lookup used by tooling: freedesktop name -> category record, or null.
lib.meta.categoryFromXdg :: string -> category | null
```

Example:

```nix
lib.meta.categoriesToXdg (with lib.categories; [ audio player ])
# => [ "AudioVideo" "Audio" "Player" ]
```

## Source of truth and desktop files

`meta.categories` is the only source catalogs use. `.desktop` and AppStream
files in build outputs are not merged into it at catalog time. Instead they
are used in two ways:

1. **Seeding.** The initial treewide import derives candidate categories from
   desktop files (see [Rollout](#rollout)).
2. **Consistency checking.** CI compares them against `meta` (see
   [CI checks](#ci-checks)).

The reason for this split: build outputs are only visible for packages that
have been built and substituted. search.nixos.org adopted an output-derived
approach in 2026 and immediately hit gaps for wrapped applications (Chromium
and 27 others), packages excluded from Hydra (Firefox, Neovim), and anything
without a desktop entry (every CLI tool and server). Evaluation-time metadata
has none of those gaps, and a single source of truth avoids precedence rules.

## `makeDesktopItem` integration

`makeDesktopItem`'s `categories` argument accepts `lib.categories` records in
addition to strings. Records are expanded with `lib.meta.categoriesToXdg`, so
implied main categories are emitted automatically, as `desktop-file-validate`
expects. Strings keep working unchanged.

```nix
{ lib, stdenv, makeDesktopItem, copyDesktopItems }:

stdenv.mkDerivation (finalAttrs: {
  pname = "example-player";
  # ...
  nativeBuildInputs = [ copyDesktopItems ];

  desktopItems = [
    (makeDesktopItem {
      name = "example-player";
      desktopName = "Example Player";
      exec = "example-player %U";
      categories = finalAttrs.meta.categories;   # → "AudioVideo;Audio;Player;"
      keywords = finalAttrs.meta.keywords;
    })
  ];

  meta = {
    description = "Plays music";
    categories = with lib.categories; [ audio player ];
    keywords = [ "mp3" "flac" "playlist" ];
  };
})
```

This turns `meta` into the single place a packager writes categories. The
desktop entry is generated from it instead of being maintained in parallel.

## CI checks

All checks are **non-blocking** (reported as warnings or a neutral status in
eka-ci). None of them prevent a package from being merged.

| Check | Trigger |
|---|---|
| Missing categories | A package installs a visible `share/applications/*.desktop` file (no `NoDisplay=true`) or sets `meta.mainProgram`, but `meta.categories` is empty. The warning includes suggestions derived from the desktop file via `lib.meta.categoryFromXdg`. |
| Desktop mismatch | Both are present, but the expanded `meta.categories` and the desktop file's `Categories=` share no top-level category. |
| Redundant parent | `meta.categories` lists a category together with one of its own ancestors. |
| Deprecated category | A category with `deprecated = true` is used. The warning names `replacedBy`. |
| Keyword style | Keywords that are not lowercase-hyphenated, or more than 10 of them. |

Changes that only touch `meta.categories` or `meta.keywords` produce no
rebuilds and should be treated as low-risk, quick-to-merge PRs. Going from no
category to an imperfect one is an improvement.

## `ekapkgs search` integration

The `ekapkgs-cli` search index (`search.db`) gains two tables:

```sql
CREATE TABLE IF NOT EXISTS categories (
    short_name  TEXT PRIMARY KEY,
    name        TEXT NOT NULL,
    description TEXT NOT NULL,
    parent      TEXT,
    xdg         TEXT
);

CREATE TABLE IF NOT EXISTS package_categories (
    attr      TEXT NOT NULL,
    category  TEXT NOT NULL,   -- short_name, expanded with ancestors
    position  INTEGER,         -- index in meta.categories; NULL if implied
    PRIMARY KEY (attr, category)
);
```

`categories` is filled from `lib.categories` of the flake being indexed, so
the CLI never hardcodes the vocabulary and stays correct as the vocabulary
changes. `package_categories` stores the *expanded* set so that filtering by
a parent (`network`) finds everything below it. `meta.keywords` is added to
the existing `packages_fts` full-text index.

New and changed commands:

```console
$ ekapkgs search packages --category webBrowser
$ ekapkgs search packages --category audio --category recorder   # repeated = AND
$ ekapkgs search packages vim --category textEditor              # query + filter
$ ekapkgs search categories                                      # vocabulary tree with package counts
$ ekapkgs search categories --json
```

- Category names on the command line match `shortName` case-insensitively,
  and also accept the freedesktop name (`--category WebBrowser`).
- Results show the primary category.
- `--json` output for packages gains `categories` (explicit entries, ordered)
  and `keywords`.

## Governance

The vocabulary lives in nix-lib and is changed by PR. A PR adding a category
must include:

1. A `description` that works as a yes/no membership test.
2. At least five existing ekapkgs packages that belong in it, which the PR
   should also categorize. crates.io asks for "a dozen or so" with real usage;
   five is proportionate to a smaller package set.
3. An argument that it does not overlap an existing category.
4. The `xdg` mapping, if a freedesktop equivalent exists.

Renaming or splitting a category never breaks evaluation. The old name stays
with `deprecated = true` and `replacedBy` for one release cycle while CI flags
its users, then is removed. Because the vocabulary and every package live in
the same repositories, the migration can be done in the same PR. Packages are
never moved or renamed when categories change, because categories have no
relationship to file paths. Gentoo, where categories are part of a package's
identity, recorded 239 cross-category package moves between 2020 and 2026.

Changes to the freedesktop registry (such as the 2026 `HealthFitness`
addition) are tracked by the same process. They are not imported
automatically.

# Example usage

```nix
# A GUI web browser
meta.categories = with lib.categories; [ webBrowser ];

# A terminal music player
meta.categories = with lib.categories; [ audio player ];
meta.keywords = [ "tui" "mpd" ];

# A video editor that also records the screen
meta.categories = with lib.categories; [ audioVideoEditing video recorder ];

# A reverse proxy
meta.categories = with lib.categories; [ proxyServer webServer ];

# A password manager with a CLI
meta.categories = with lib.categories; [ passwordManager ];
meta.keywords = [ "secrets" "pass" ];

# A roguelike
meta.categories = with lib.categories; [ rolePlaying ];
meta.keywords = [ "roguelike" "ascii" ];

# A C compiler
meta.categories = with lib.categories; [ compiler ];

# A library: leave unset
```

```console
$ ekapkgs search packages --category webBrowser
firefox       Network › Web Browser   A web browser built from Firefox source tree
chromium      Network › Web Browser   An open source web browser from Google
lynx          Network › Web Browser   A text-mode web browser
...
```

# Rollout

1. **Vocabulary and type.** Land `lib.categories`, the `lib.meta` helpers,
   and the `check-meta.nix` changes in nix-lib and corepkgs. No packages
   change.
2. **Seeding from desktop files.** A script builds or substitutes ekapkgs
   packages, parses `share/applications/*.desktop`, maps `Categories=` through
   `lib.meta.categoryFromXdg`, and opens treewide PRs grouped by top-level
   category for review. Unmappable desktop categories are reported, not
   guessed.
3. **Seeding from history.** Most ekapkgs packages originated in nixpkgs.
   Their pre-`by-name` nixpkgs directory (e.g.
   `pkgs/applications/audio/<name>`, `pkgs/servers/http/<name>`) is a usable
   hint for CLI tools and servers, which have no desktop files. A mapping
   from old directories to categories produces a second batch of reviewed
   PRs.
4. **Consumers.** Ship the `ekapkgs search` changes and the eka-ci checks.
   Report coverage (categorized packages ÷ packages with a desktop file or
   `mainProgram`) in CI so progress is visible.
5. **makeDesktopItem.** Convert the existing `makeDesktopItem` callers
   (about 40 in ekapkgs) to derive `categories` from `meta`.

# Prior art

**NixOS RFC 146** ("Meta.Categories, not Filesystem Directory Trees") was
merged in July 2024. It proposed `meta.categories` as a list drawn from
`lib.categories`, with the first element most important, and recommended a
categorization team. It deliberately left the vocabulary undecided. As of
late 2026 there is still no `lib.categories` in nixpkgs. The team deadlocked
over whether to land the field or the vocabulary first, and the 2026
implementation attempt (nixpkgs#559645) imported Debtags wholesale (26
facets, ~518 tags). That drew strong objections: a crossword game needed nine
entries, the serialized JSON lost the facet key, and Debtags had already been
retired upstream.

This EEP keeps RFC 146's core shape (a list of `lib.categories` records, the
first entry primary) and differs where RFC 146 stalled:

- It ships a concrete vocabulary instead of deferring it.
- It names the consumer the RFC's reviewers kept asking for.
- It sizes the vocabulary for a filter UI.
- It injects `shortName` so serialized values keep their key.
- It specifies cheap validation, non-blocking checks and a process for
  adding categories.

Main objections raised in the RFC 146 discussion, and how this EEP responds:

| Objection | Response |
|---|---|
| "What is this for?" | `ekapkgs search --category`, specified here |
| "The cost may be significant" | Optional, non-blocking, no rebuilds |
| "Useless without curation" | Closed vocabulary, admission criteria |
| "Optional metadata decays" | CI coverage reporting; makeDesktopItem derives from it so it is used |
| "Use Repology/Wikidata" | Repology passes through 18 different strings for Firefox; Wikidata covers ~5% of nixpkgs |

**freedesktop.org Desktop Menu Specification.** 14 main and 137 additional
categories. It is the vocabulary behind `.desktop` files and AppStream, and
the basis for the v1 vocabulary here. Its known weaknesses are being
desktop-centric, mixing toolkit tags with topics, having catch-all `Utility`
and `System` buckets, and being slow to change (`HealthFitness` took three
years). These motivate the exclusions and Ekala-only extensions above.

**GNOME Software, KDE Discover, Flathub, elementary AppCenter.** All consume
freedesktop categories but present them through their own 6 to 17 top-level
groupings, defined separately from the data. This is why `meta.categories`
stores fine-grained purpose and leaves presentation to the catalog. Flathub
also takes the first main category as primary, and treats unknown or
missing categories as errors.

**Snap Store, Apple App Store, Google Play, Microsoft Store.** Each uses a
small fixed list with a primary category and at most one secondary (Google
Play allows exactly one), plus a dedicated game-genre subtree. This is the
source of the ordering and cap rules.

**crates.io.** 104 curated categories in an in-repo `categories.toml`, at
most 5 per crate, unknown slugs rejected since 2024 (previously warned and
ignored, which was found to be unfixable after publication). Separate
freeform keywords. New categories require usage evidence. This is the model
for both the `categories`/`keywords` split and the admission criteria.

**PyPI trove classifiers.** Controlled, rejects unknown and deprecated
values, and provides a deprecated-to-replacement map. It is also a cautionary
tale: 896 classifiers, 5 levels deep, mixing topic, framework version,
license and OS on one axis.

**Hackage.** A freeform `category:` field with no vocabulary, resulting in
1,257 distinct values and duplicates like "Network API(s)/NetworkAPI(s)". A
later tag layer normalizes after the fact but never fixed the source.

**Debian.** One archive *section* per package, which mixes topic, artifact
kind and language ecosystem (`libs`, `python` and `doc` are among the largest
sections). Debtags (faceted, ~600 tags, crowdsourced through a separate
website) reached only 37% coverage. Only 8% of packages got a purpose facet.
It was retired in 2023–2025 for lack of maintainers. The lessons applied here
are to keep the vocabulary small, keep data in the package expression where
it is reviewed with the package, and avoid facets nobody consumes.

**Fedora/openSUSE RPM `Group:`.** A weakly-linted documentation file. It
decayed once `dnf` stopped displaying it, and was removed from Fedora in
2019. The lessons are to validate mechanically and to ship a consumer with
the field.

**Gentoo, FreeBSD ports, pkgsrc, MacPorts.** Controlled vocabularies (60–175
entries) that survive because tooling hard-fails on invalid values. Because
categories double as directories, every new category forces package moves
(FreeBSD moved 142 ports for one new category in 2024). Ekala's flat layout
already avoids this, and categories must never become paths again.

**search.nixos.org (2026).** Added category browsing derived from desktop
files and AppStream data in the binary cache. It proves demand, and its gaps
(wrapped, unbuilt, unfree and CLI packages) motivate using evaluation-time
metadata as the source of truth.

# Non-goals

- **Kind or interface (GUI/CLI/TUI/service/library/font).** This is an
  orthogonal axis, mostly inferable from outputs. It is deferred to future
  work rather than mixed into topical categories.
- **Curated collections** ("recommended browsers", installable bundles like
  Debian tasks or Fedora comps). These are editorial and owned, while
  categories are descriptive. A collection can be layered on top later.
- **Maintenance or update groupings.** Who maintains a package and how it is
  updated is unrelated to what it is for.
- **SBOM component type.** EEP 0044 covers SBOM metadata. CycloneDX's
  `type` field is not a category.
- **Language package sets.** Satellite package sets (python-packages,
  haskell-pkgs, …) may use `meta.categories` for packages that are end-user
  applications, but categorizing libraries is out of scope.

# Unresolved questions

- **Cap of 3 vs 5.** Three matches the app stores. Five matches crates.io and
  gives more room for cross-listing (e.g. a game that is also an emulator
  frontend and a launcher).
- **Keep `settings` as top-level?** Flathub folds it into `system` because it
  holds very few apps. Keeping it preserves a one-to-one mapping with
  freedesktop main categories.
- **Single parent vs multiple parents.** A single canonical parent keeps
  expansion deterministic but loses freedesktop's `Email → Office | Network`
  nuance. Allowing `parents = [ ... ]` would let `email` appear under both
  automatically, at the cost of more complex expansion and catalog counts.
- **Out-of-tree extension.** Should overlays and third-party repositories be
  able to add categories without a nix-lib change? This proposal says no, to
  keep the vocabulary closed. A `config.allowUnknownCategories` escape hatch
  for out-of-tree code built against an older nix-lib is possible.
- **Server category scope.** Whether `server` should be a top-level category,
  or whether servers belong under their topical parent (`databaseServer`
  under `development`, `mediaServer` under `audioVideo`) with "is a service"
  expressed by the future kind axis instead.

# Future work

- **Kind axis.** A separate attribute modeled on AppStream component types
  (`desktop-application`, `console-application`, `service`, `font`, `library`,
  …), largely derived from outputs (`share/applications`, `bin/`, systemd
  units, `share/fonts`). It would let a catalog show "GUI web browsers" by
  intersecting the two axes.
- **AppStream export.** Generate AppStream catalog XML from `meta`, plus
  icons and metainfo from outputs, so GNOME Software and KDE Discover can
  browse ekapkgs through a PackageKit or Flatpak-style backend.
- **Graphical catalog.** A web or TUI catalog (possibly in eka-ci's
  frontend, or the ekaos-install TUI for picking a browser during install)
  built on the same index.
- **EkaOS service cross-links.** Link `server` packages to the EkaOS
  service modules that run them.
- **Curated collections.** Owned, editorial lists ("starter desktop", "audio
  production") referencing packages by attribute name, so a removed package
  fails evaluation instead of going silently stale.
- **Upstreaming.** Offer the vocabulary and helpers to nixpkgs as a concrete
  implementation of RFC 146.

# Changes

N/A
