---
EEP: 0052
Title: A fonts.<font> package scope for ekapkgs
Author: Jonathan Ringer
Status: Accepted
Type: Standards Track
Topic: Packaging
Created: 2026-12-26
---

# Motivation

Ekapkgs has roughly 150 packages whose only job is to install font files into
`share/fonts` (or `share/X11/fonts`). They currently live in the flat
top-level namespace next to compilers, servers and desktop applications. Their
names show it:

- **Redundant, inconsistent affixes.** The same idea is spelled
  `dejavu_fonts`, `noto-fonts`, `cantarell-fonts`, `hack-font`, `dina-font`,
  `font-awesome`, `freefont_ttf`, `terminus_font`, `terminus_font_ttf`,
  `_3270font` and `oxygenfonts`. The suffix exists only to avoid colliding
  with, or being mistaken for, software of the same name.
- **Collisions with software.** `inter`, `hermit`, `recursive`, `rubik`,
  `monoid`, `overpass`, `spleen` and `theano` are all plausible names for
  programs or libraries. Today the first one to be packaged wins the bare name.
  `theano` already is a Python library in most distributions.
- **No grouping.** There is no way to ask the package set "which fonts do you
  have?" short of guessing at name patterns. EEP 0051's `meta.categories`
  deliberately does not cover fonts, since fonts are not end-user software
  with a purpose, and defers the "kind" axis (where fonts would live) to
  future work.
- **Fonts are never used on their own.** Nobody runs a font. A font package is
  consumed by exactly one kind of thing: a fontconfig configuration, which in
  practice means EkaOS's `fonts.packages`, a home module, `makeFontsConf`, or
  a document toolchain. That is the same shape as `vimPlugins`, which are only
  consumed by a Vim or Neovim configuration.

Ekapkgs already groups narrow-use packages this way: `vimPlugins`,
`python3Packages`, `haskellPackages`, `perlPackages`, `texlivePackages`,
`gstreamer`, `docbook-xml-dtd`. This proposal adds `fonts` to that list:

```nix
fonts.packages = with pkgs.fonts; [ dejavu noto noto-color-emoji jetbrains-mono ];
```

Nixpkgs considered and rejected exactly this in 2016
([NixOS/nixpkgs#18928](https://github.com/NixOS/nixpkgs/pull/18928)). This
EEP deliberately departs from the nixpkgs convention, and the
[Prior art](#prior-art) section addresses the objections raised there.

# Design goals

1. **A mechanical membership test.** Whether a package belongs in `fonts`
   must be answerable by looking at its outputs, not by judgement. This is the
   answer to the taxonomy objection from the nixpkgs discussion.
2. **Names describe the font, not the packaging.** Inside a scope called
   `fonts`, the `-fonts`, `_ttf` and `font-` affixes carry no information.
3. **Same structure as existing scopes.** The scope is built the way
   `vimPlugins` is: an auto-called directory, an overrides file, and a
   `config.overlays.fonts` hook for users. No new library machinery.
4. **Nothing breaks.** Every existing top-level name keeps evaluating through
   the nixpkgs-compatibility aliases.
5. **Not a precedent for a general taxonomy.** Scopes are not categories. This
   EEP states the criteria a future scope must meet, so `fonts` does not open
   the door to `compilers.*` or `browsers.*`.

# Specification

## Membership

A package belongs in `fonts` if and only if:

1. Its outputs consist of font files (`.ttf`, `.otf`, `.ttc`, `.woff`,
   `.woff2`, `.pcf`, `.bdf`, `.pfb`, `.psf` and friends), plus whatever
   metadata accompanies them: `fonts.dir`, `fonts.alias`, fontconfig snippets
   under `etc/fonts/conf.d`, licenses and documentation; and
2. It installs no executables (`bin/`, `libexec/`) and no libraries (`lib/`
   other than fontconfig data).

This follows the rule suggested in the original nixpkgs PR: the scope contains
packages *that are fonts*, not packages *that contain fonts*. So:

| Package | In `fonts`? | Why |
|---|---|---|
| `dejavu_fonts`, `noto-fonts`, `jetbrains-mono`, `font-awesome` | Yes | Only font files |
| `font-adobe-75dpi`, `font-misc-misc` (X11 core fonts) | Yes | Only font files and `fonts.dir` |
| `console-setup`, `spleen` (PSF console fonts) | `spleen` yes, `console-setup` no | `console-setup` ships scripts |
| `ghostscript`, `grub2`, `kitty`, `mpv`, `vlc` | No | Software that bundles fonts |
| `fontconfig`, `fontforge`, `font-manager`, `gnome-font-viewer`, `nerd-font-patcher`, `xfontsel` | No | Tools for working with fonts |
| `soundfont-fluid` | No | Not a typeface |
| `cfonts` | No | A CLI that renders text |
| `installFonts`, `makeFontsConf`, `makeFontsCache` | No | Build support (see [Build support](#build-support)) |

A font *build tool* bundled with a font (for example a font whose derivation
also installs a patching script) belongs in `fonts` only if the tool is moved
to a separate output or a separate top-level package.

## Layout

The scope is defined in corepkgs, because corepkgs already carries fonts that
the base system needs (`dejavu_fonts` for fontconfig's default configuration,
`unifont` for GRUB and the console). Ekapkgs extends it.

```
corepkgs/
  fonts/
    default.nix        # scope definition (see below)
    fonts.nix          # overrides, variants and nested families
    pkgs/
      dejavu/default.nix
      unifont/default.nix

ekapkgs/
  fonts/
    fonts.nix          # ekapkgs overrides
    pkgs/
      noto/default.nix
      noto-cjk-sans/default.nix
      jetbrains-mono/default.nix
      adobe-75dpi/default.nix
      ...
```

The scope is constructed like `vimPlugins`:

```nix
# corepkgs/fonts/default.nix
final: prev:
let
  inherit (final) lib;

  base = self: {
    callPackage = lib.callPackageWith (final // self);
    inherit (final) installFonts;
  };

  fonts = lib.pipe base [
    (lib.extends (lib.packageSets.mkAutoCalledPackageDir ./pkgs))
    (lib.extends (import ./fonts.nix))
    (lib.extends (lib.composeManyExtensions final.config.overlays.fonts))
    lib.makeExtensible
  ];
in
{
  fonts = lib.recurseIntoAttrs fonts;
}
```

Ekapkgs adds its directory through the same `overlays.fonts` option that
users get:

```nix
# ekapkgs/pkgs-module.nix
config.overlays.fonts = [
  (lib.packageSets.mkAutoCalledPackageDir ./fonts/pkgs)
  (import ./fonts/fonts.nix)
];
```

`fonts` is added to `packageScopes` in `all-packages.nix` and to
`ci/repos-packages.nix`, so eka-ci builds the scope, `ekapkgs-update` updates
it, and `ekapkgs search` indexes it.

## Naming

Within the scope:

1. **The attribute name is the font family**, lowercase and hyphenated, with
   any `font`, `fonts`, `-font`, `-fonts`, `_ttf` affix removed:
   `dejavu_fonts` → `fonts.dejavu`, `hack-font` → `fonts.hack`,
   `_3270font` → `fonts."3270"`, `cantarell-fonts` → `fonts.cantarell`.
2. **The affix stays if it is part of the family's actual name.**
   Upstream calls it "Font Awesome", so the name is `fonts.font-awesome`,
   not `fonts.awesome`.
   Likewise `fonts.ultimate-oldschool-pc-font-pack` and `fonts.national-park`.
   When in doubt, use the name on the upstream website.
3. **X11 core fonts drop the `font-` prefix** that X.Org uses for every
   module: `font-adobe-75dpi` → `fonts.adobe-75dpi`,
   `font-misc-misc` → `fonts.misc-misc`.
4. **Formats are variants, not separate names.** When a family is offered in
   more than one format, the default is the format fontconfig handles best
   (usually OTF or TTF), and the others are `passthru.variants`:
   `terminus_font` and `terminus_font_ttf` become `fonts.terminus` (PCF) and
   `fonts.terminus.ttf`. Subsets follow the same rule, as
   `dejavu_fonts.minimal` already does: `fonts.dejavu.minimal`.
5. **Large families with independently installable members are nested.**
   Families that ship dozens of separately useful members use a nested
   attribute set, built with `lib.recurseIntoAttrs`:
   `fonts.nerd.jetbrains-mono`, `fonts.noto.cjk-sans`,
   `fonts.noto.color-emoji`. A family is only nested once it has at least
   three members in the scope; until then members stay flat
   (`fonts.noto-cjk-sans`).

## Package names

The attribute name is not the store path name. Inside the scope the
attribute is `fonts.dejavu`, but a store path called `dejavu-2.37` is
ambiguous in `nix-store -q` output, garbage collector roots and SBOMs.

Font derivations therefore set `pname = "font-<attr>"`:

```nix
# ekapkgs/fonts/pkgs/jetbrains-mono/default.nix
{ lib, stdenvNoCC, fetchzip, installFonts }:

stdenvNoCC.mkDerivation (finalAttrs: {
  pname = "font-jetbrains-mono";
  version = "2.304";

  src = fetchzip {
    url = "https://github.com/JetBrains/JetBrainsMono/releases/download/v${finalAttrs.version}/JetBrainsMono-${finalAttrs.version}.zip";
    hash = "sha256-...";
    stripRoot = false;
  };

  nativeBuildInputs = [ installFonts ];

  meta = {
    description = "Typeface made for developers";
    homepage = "https://www.jetbrains.com/lp/mono/";
    license = lib.licenses.ofl;
    platforms = lib.platforms.all;
  };
})
```

The `font-` prefix sorts font store paths together, matches the X.Org module
naming that already exists in the set, and matches the Fedora and Arch
convention of a common prefix. (Debian uses `fonts-`; see
[Unresolved questions](#unresolved-questions).)

## Referencing fonts from other packages

Packages that need a font take the scope as an argument:

```nix
{ lib, stdenv, fontconfig, fonts }:

stdenv.mkDerivation {
  # ...
  configureFlags = [ "--with-default-fonts=${fonts.dejavu.minimal}" ];
}
```

The few dozen references to `dejavu_fonts`, `noto-fonts` and `unifont` in
corepkgs and ekapkgs (fontconfig, `makeFontsConf`, cups-filters,
libcupsfilters, GRUB and others) are converted in the same change that moves
the packages. Packages are never moved without their callers being updated,
so the top-level aliases are only used by out-of-tree code.

## Build support

`installFonts`, `makeFontsConf` and `makeFontsCache` stay at top level. They
are build helpers, not fonts, and are used by packages outside the scope.
`installFonts` is inherited into the scope's base so that font expressions
can request it without reaching into top level.

## EkaOS

`fonts.packages` keeps its type, `listOf package`. Its example and
documentation change to the scope form:

```nix
fonts.packages = with pkgs.fonts; [ noto noto.color-emoji jetbrains-mono ];
```

`fonts.enableDefaultPackages` and the munin module use
`pkgs.fonts.dejavu`. Home modules that take font packages follow the same
pattern.

Because `fonts` is also the EkaOS option namespace, `with pkgs.fonts;` reads
naturally inside `fonts.packages`, and there is no ambiguity: one is an
option path and the other is a package attribute path.

## Compatibility

Every moved top-level name is added to `aliases/nixpkgs.nix`, which is already
gated by `config.aliases.nixpkgs`:

```nix
dejavu_fonts = self.fonts.dejavu;
noto-fonts = self.fonts.noto;
noto-fonts-color-emoji = self.fonts.noto.color-emoji;
terminus_font_ttf = self.fonts.terminus.ttf;
font-adobe-75dpi = self.fonts.adobe-75dpi;
```

These aliases are permanent for as long as nixpkgs compatibility is offered,
like every other entry in that file. Configurations ported from NixOS
(`fonts.packages = [ pkgs.noto-fonts ];`) keep working unchanged. In-tree
code is not allowed to use them; CI evaluates ekapkgs with
`config.aliases.nixpkgs = false` to enforce this.

Moving a font changes its `pname`, and therefore its store path, so every
moved font is rebuilt once. Fonts are fixed-output downloads plus a copy, so
this costs almost nothing.

## CI checks

Like the checks in EEP 0051, these are **non-blocking**.

| Check | Trigger |
|---|---|
| Font outside scope | A top-level package's outputs contain only font files and font metadata. Suggests moving it into `fonts`. |
| Non-font in scope | A package in `fonts` installs `bin/`, `libexec/` or a non-fontconfig `lib/`. |
| Redundant affix | A `fonts.*` attribute name begins or ends with `font`, `fonts` or `ttf`, and is not on a short allowlist of real family names (`font-awesome`, `ultimate-oldschool-pc-font-pack`, ...). |
| pname prefix | A package in `fonts` has a `pname` that does not start with `font-`. |

The first two checks need build outputs, and run on eka-ci's post-build
hooks. The last two are evaluation-only.

## `ekapkgs search` integration

No new mechanism is needed. Once `fonts` is listed in `packageScopes`, scoped
packages are indexed under their full attribute path:

```console
$ ekapkgs search packages dejavu
fonts.dejavu           2.37   Typeface family based on the Bitstream Vera fonts
fonts.dejavu.minimal   2.37   Typeface family based on the Bitstream Vera fonts (DejaVu Sans only)

$ ekapkgs search packages --scope fonts mono
fonts.jetbrains-mono   2.304  Typeface made for developers
fonts.fira-mono        3.2    Monospace version of the Fira Sans typeface
fonts.nerd.jetbrains-mono ...
```

`--scope <name>` is a new filter that restricts results to one package
scope. It is useful for every scope (`--scope vimPlugins`,
`--scope python3Packages`), not just `fonts`. `ekapkgs search` also matches
a query against the old name through the alias table, so searching
`noto-fonts` finds `fonts.noto`.

# Criteria for future scopes

`fonts` must not become the first step toward a directory-tree taxonomy
encoded in attribute paths. EEP 0051's `meta.categories` is the general
mechanism for "what is this for". A new top-level package scope is justified
only when all of the following hold:

1. **Narrow consumer.** The packages are consumed by one kind of program or
   configuration option (a Vim configuration, a Python interpreter,
   fontconfig) and are not run directly by users.
2. **Mechanical membership.** Whether a package belongs can be decided from
   its outputs or build system, with no judgement involved.
3. **Naming pressure.** A flat namespace forces redundant affixes or causes
   collisions with unrelated software.
4. **Scale.** There are enough members (dozens, not a handful) that grouping
   them improves discovery.

`fonts` meets all four. A hypothetical `compilers` or `browsers` scope fails
the first two: compilers are run directly, and "is a compiler" is a judgement
(is `nasm`? is `protoc`? is `sass`?). Those remain top-level packages with
`meta.categories`.

# Rollout

1. **Scope skeleton.** Add `corepkgs/fonts/` with the scope definition,
   `overlays.fonts`, and move `dejavu_fonts` and `unifont`. Add aliases.
   Update corepkgs callers (fontconfig, cups-filters, libcupsfilters, GRUB).
2. **Ekapkgs move.** Add `ekapkgs/fonts/`, move the roughly 150 font packages
   identified by the "font outside scope" check, rename them per
   [Naming](#naming), add aliases, update callers and EkaOS modules. This is
   one mechanical PR per first letter or per family, so each is reviewable.
3. **Consumers.** Add `fonts` to `packageScopes` and
   `ci/repos-packages.nix`. Ship `ekapkgs search --scope`.
4. **Checks.** Enable the CI checks so new fonts land in the scope.
5. **Documentation.** Update the corepkgs and ekapkgs AGENTS.md porting
   checklists: a font ported from nixpkgs goes in `fonts/pkgs/<family>`,
   with the affix removed and an alias added.

# Prior art

**NixOS/nixpkgs#18928 (2016), "Create top-level fonts namespace".** Moved
every package under `pkgs/data/fonts` into a `fonts` attribute set, with
aliases for the old names. Reviewers were initially enthusiastic and
suggested the same cleanups proposed here (dropping `-fonts` suffixes, a
common package-name prefix). The PR was closed unmerged after Eelco Dolstra
objected. The objections, and how this EEP answers them:

| Objection | Response |
|---|---|
| "It creates a taxonomy problem. For example, the `ghostscript` package provides fonts, so should it be included in the `fonts` set?" | Membership is mechanical: a package is in `fonts` only if it *is* fonts. Ghostscript installs executables, so it stays top-level. CI checks the rule in both directions. |
| "We don't put all compilers in a `compilers` attribute set." | Agreed, and this EEP says the same. [Criteria for future scopes](#criteria-for-future-scopes) explains why fonts qualify and compilers do not. |
| "If you know about the existence of package `foo`, you might expect that `nix-env -iA nixpkgs.foo` installs it." | Nobody installs a font into a user profile with `nix-env` and expects it to work; fonts are listed in `fonts.packages`, where `with pkgs.fonts;` is the natural spelling. `ekapkgs search` finds scoped packages and old names. The old names keep working through aliases. |
| "The attribute name should match the package name." | Ekapkgs already departs from this in every scope (`vimPlugins.fzf-vim`, `python3Packages.*`, `gstreamer.gst-plugins-base`). The `font-` pname prefix keeps store paths unambiguous. |

Nixpkgs chose "option 3" from that discussion: keep fonts top-level and clean
up names case by case. Ten years later, the set still mixes `dejavu_fonts`,
`noto-fonts`, `hack-font` and `font-awesome`, which suggests case-by-case
cleanup without a structural home does not converge. Nixpkgs did later adopt
a nested set for one large family, `nerd-fonts.*`, which is the shape this
EEP generalizes.

**Debian.** Font packages use a `fonts-` prefix (`fonts-dejavu`,
`fonts-noto-color-emoji`) under the Debian Fonts Task Force naming policy,
adopted around 2011 to replace inconsistent `ttf-` and `otf-` prefixes.
Debian has no namespaces, so the prefix is its only grouping mechanism.

**Fedora.** Font packages follow `<foundry>-<family>-fonts`
(`dejavu-sans-fonts`, `google-noto-sans-fonts`), enforced by the Fonts SIG
packaging guidelines and the `fonts-rpm-macros`. Arch uses a `ttf-`/`otf-`
prefix. In each case a distribution that cannot namespace has converged on a
mandatory affix, which is the grouping a scope provides directly.

**Homebrew.** Fonts live in a separate cask tap (`homebrew/cask-fonts`,
merged into `homebrew/cask` in 2024) with a mandatory `font-` token prefix:
`brew install --cask font-jetbrains-mono`. This is the closest analogue to
the `font-` pname prefix proposed here.

**Ekapkgs scopes.** `vimPlugins`, `python3Packages`, `haskellPackages`,
`perlPackages`, `rPackages`, `texlivePackages`, `gstreamer` and
`docbook-xml-dtd` already partition packages by consumer. The
`gstreamer` and `docbook-xml-dtd` renames (documented in the ekapkgs porting
guide) are precedent for deliberately diverging from nixpkgs naming when it
improves structure.

# Non-goals

- **Moving fonts out of corepkgs or ekapkgs into a satellite repository.**
  The scope could later move to its own repository like `vim-plugins`, but
  that is a separate decision about update tooling, not about naming.
- **Font metadata.** Recording foundry, classification (serif, monospace,
  emoji), scripts covered or variable-font axes in `meta` would make
  `ekapkgs search --scope fonts` more useful, but is left to a future EEP.
- **Changing fontconfig behaviour or EkaOS defaults.** Which fonts are
  installed by default is unchanged.
- **Google Fonts.** Packaging the full Google Fonts collection
  (`fonts.google.*`) is enabled by the nesting rule but not proposed here.

# Unresolved questions

- **`font-` vs `fonts-` pname prefix.** `font-` matches X.Org and Homebrew;
  `fonts-` matches Debian and the scope name. Alternatively the pname could
  simply match upstream, accepting ambiguous store paths.
- **Where the scope is defined.** Defining it in corepkgs keeps `dejavu` and
  `unifont` in one place with the rest. The alternative is to define it in
  ekapkgs and keep corepkgs' two fonts at top level, which avoids touching
  corepkgs but leaves `dejavu_fonts` outside the scope.
- **Nesting threshold.** Three members is arbitrary. Noto has well over three
  separately useful members; most families have one.
- **Format variants.** Whether the default format should be chosen per family
  (by what fontconfig renders best) or fixed by rule (always OTF when
  available, then TTF, then bitmap).
- **Satellite repository.** Whether fonts should eventually move to their own
  repository, as `vim-plugins` did, to take them out of the ekapkgs
  evaluation and give them a dedicated update bot.

# Future work

- **Font metadata and search facets** (classification, scripts, monospace,
  variable fonts), so a user can ask for "monospace fonts with CJK coverage".
- **`fonts.packages` by name.** Allow `fonts.packages = [ "noto" "dejavu" ];`
  resolved against `pkgs.fonts`, for configurations written as data.
- **Kind axis.** EEP 0051's future kind axis (AppStream component types)
  includes `font`. Packages in the `fonts` scope can have it set
  automatically.
- **Other narrow-consumer scopes** that meet the criteria above, for example
  icon and cursor themes, which are likewise only consumed by a desktop
  configuration and are likewise named with redundant `-icon-theme` and
  `-cursors` affixes.

# Changes

N/A
