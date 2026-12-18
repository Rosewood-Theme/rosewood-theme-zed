# Rosewood Theme (Zed) — working notes for Claude

The Zed port of Rosewood Theme (6 variants: Rosewood/Spruce/Mahogany dark,
plus a light counterpart for each — Aspen/Birch/Maple). This repo holds
only what Zed's extension packaging needs: `extension.toml` and
`themes/*.json` — nothing else. The source template lives in its own
`theme-template/` folder, deliberately *not* under `themes/` — see the
packaging note below for why.

**The palette and the build tooling do not live here.** `pinecone.config.js`
and `scripts/build-zed.mjs` live in the head repo:
https://github.com/Rosewood-Theme/rosewood-theme — it writes its output
into this repo's `themes/` folder (expects this repo checked out as a
sibling directory). Read the head repo's README and CLAUDE.md first for
*why* a role exists and how to regenerate; don't hand-edit
`themes/<family>.json` here, since a rebuild just overwrites it.

## Regenerating theme files

From the head repo:

```sh
npm run build:zed                      # all 3 families (6 variants)
ZED_FAMILIES=rosewood npm run build:zed   # just the Rosewood/Aspen pair
```

## Format notes specific to this port

- Zed groups a dark/light pair into one **theme family** file (its own
  bundled "One" theme pairs "One Dark"/"One Light" the same way) rather
  than one file per variant the way the Sublime and JetBrains ports do.
  Rosewood's 3 hue-paired families — `rosewood.json` (Rosewood + Aspen),
  `spruce.json` (Spruce + Birch), `mahogany.json` (Mahogany + Maple) —
  follow that same shape, named for the pairing PALETTE.md's own tables
  already group by (see pinecone.config.js's comments on why each light
  variant reuses its dark counterpart's hues).
- Syntax highlighting is a flat, tree-sitter-style category map (`keyword`,
  `function`, `string.escape`, `punctuation.bracket`, …), not TextMate
  scope selectors — a different shape from every other port's scope-based
  approach. The category names were taken from Zed's own bundled `One`
  theme (`assets/themes/one/one.json` in zed-industries/zed), since
  neither the schema nor the docs page enumerate them — the schema's
  `syntax` key is just an open string-keyed map. If a language shows an
  unstyled or wrongly-colored token, check that language's own tree-sitter
  `highlights.scm` query for which capture name it actually uses before
  assuming the template is missing a role — the same "verify against the
  real source, don't guess" instinct the JetBrains port's
  `baseAttributes` gotcha needed, just for tree-sitter captures instead of
  IntelliJ attribute keys.
- Zed's schema has one `panel.background` key for every dock (left/right/
  bottom), unlike VS Code's and Sublime's separate `sideBar.background`
  (→ `$base`) vs. bottom `panel.background` (→ `$surface`). This port uses
  `$base` for Zed's single `panel.background`, prioritizing the
  always-visible project panel (closer to "sidebar") over the
  occasionally-open terminal/dock panel — a real tradeoff, not an
  oversight, since the schema can't express both.
- `$role/NN` placeholders resolve to 8-digit `#rrggbbaa` hex, which Zed's
  theme schema accepts syntactically for any color field — but GPUI
  doesn't actually render the translucency: three different alpha values
  on the same role (70%/60%/40%) rendered pixel-identical in a real Zed
  window, confirmed live via direct screenshot comparison, even though the
  alpha channel is carried through gpui's own source faithfully end to end
  (`style_run.color`, a full `Hsla`, flows straight into
  `prepare_glyph_run` in `crates/gpui/src/text_system/line.rs`). Likely the
  same family of issue as
  [zed-industries/zed#33050](https://github.com/zed-industries/zed/issues/33050)
  and
  [#55972](https://github.com/zed-industries/zed/issues/55972), which
  document GPUI's alpha compositing behaving unlike a standard source-over
  blend elsewhere (stacked translucent backgrounds, transparent window
  effects) — not confirmed as the exact same root cause for text glyphs
  specifically, but consistent with it. `build-zed.mjs`'s `solidify()`
  walks the whole generated style/syntax object after substitution and
  replaces every `#rrggbbaa` value with a solid, pre-blended-against-`$base`
  equivalent instead of depending on this at all, for every translucent
  role across the whole template (comments, git-status colors, diagnostic
  backgrounds, dim ANSI colors, borders) — not just the ones that were
  visibly broken, since there's no way to tell which ones silently aren't
  working without testing each individually, and a solid color costs
  nothing next to one that's supposed to be translucent anyway.

## Semantic highlighting (LSP)

Zed supports LSP semantic tokens (`semantic_tokens` setting, off by
default), but — unlike VS Code's `semanticTokenColors` theme block — the
token-type/modifier-to-style mapping isn't part of the theme file at all.
It lives in `global_lsp_settings.semantic_token_rules` in **settings.json**,
and Zed's own shipped defaults
(`assets/settings/default_semantic_token_rules.json` in zed-industries/zed)
already map nearly every standard LSP token type to one of our existing
`syntax` keys — `parameter` → `variable.parameter` (`$parameter`),
`enumMember` → `variant` (`$class`), `decorator` → `attribute`/`function`
(`$function`), etc. Combined with the dot-prefix fallback below, this port
needed zero additional work to get semantic highlighting mostly "for free"
once a user turns it on — confirmed live (Zed's own `dev: open highlights
tree view` command) against a real TypeScript file with vtsls running, not
just from reading the defaults file.

**Confirmed gap:** Zed's default rules don't key off the `readonly` or
`static` modifiers at all — a `static readonly` class field still resolves
through the bare `property`/`variable` rule (`token_modifiers: []` matches
regardless of what *other* modifiers the token also has), so it renders
identically to a plain field. VS Code's `semanticTokenColors` does
distinguish these (`variable.readonly`/`property.readonly` → `$constant`).
Since a theme-only extension can't ship settings.json content (Zed's
publishing rules: "Only provide themes and nothing else"), this can't be
closed from inside the extension — it's a documented, deliberate gap, not
a bug. Anyone who wants the VS Code-equivalent distinction can add this to
their own settings.json:

```json
{
  "global_lsp_settings": {
    "semantic_token_rules": [
      { "token_type": "property", "token_modifiers": ["readonly"], "style": ["constant", "property"] },
      { "token_type": "variable", "token_modifiers": ["readonly"], "style": ["constant", "variable"] }
    ]
  }
}
```

**The dot-prefix fallback that makes the above work at all:** confirmed by
reading `SyntaxTheme::highlight_id` in `crates/syntax_theme/src/
syntax_theme.rs` (zed-industries/zed) — an unmatched capture or style name
like `type.class.definition` or `keyword.declaration` falls back to the
longest prefix already in the theme (`type`, `keyword`) rather than going
unstyled. Verified live in the highlights tree view too (e.g. `type.builtin
→ type`, `keyword.declaration → keyword`). This is the main reason this
port's syntax map can stay this flat and still cover languages its author
never explicitly tested.

## Verification loop

Same as the head repo's: after a rebuild, read the resolved JSON straight
out of `themes/<family>.json` with `python3 -c "import json; ..."` first —
nearly free, and confirms a hex value landed correctly. Reserve an actual
Zed reload (symlink the generated files into `~/.config/zed/themes/`, set
`"theme"` in `~/.config/zed/settings.json`) for when you need to see
rendering, and be careful about *which* Zed window a screenshot actually
targets — see the native-app-screenshot gotchas already written up for the
Sublime Text port; the same risk of grabbing an unrelated window applies
here, and is worse if other windows are being used concurrently while a
capture runs.

## Packaging / publishing

Published: PR to
[zed-industries/extensions](https://github.com/zed-industries/extensions)
(the extension goes in as a git submodule, plus an `extensions.toml`
entry) — https://github.com/zed-industries/extensions/pull/8720, opened
from a personal fork (`ksalesin/extensions`) per that repo's own guidance
to fork to a personal account rather than an org, so maintainers can push
fixes. Two naming constraints that mattered before submitting: the
extension id can't contain "zed"/"Zed"/"extension" (ours is
`rosewood-code-theme`, chosen to dodge both that rule and an unrelated,
already-registered `rosewood-theme` id by a different author), and a
theme-only extension should contain nothing but themes. At most 3 PRs can
be open at once on that repo, and an untested submission gets closed
without feedback — test locally first.

**CI packaging gotcha (found via the PR's own failing required check, not
caught by local `zed: install dev extension` testing):** Zed's actual
packaging step (`zed-extension` CLI, run by that repo's CI) tries to
parse and validate *every* `.json` file under `themes/` as a full theme
family — it isn't scoped to files actually referenced anywhere. The first
version of this port kept the source template
(`_pinecone-zed-theme-template.json`) alongside the generated output in
`themes/`, matching the JetBrains/Sublime convention of templates living
next to what they generate — but that template is just a `style`
fragment, not a full `{name, author, themes}` document, so CI failed with
`missing field "name"` at the template's own last line. Fixed by moving
the template into its own `theme-template/` folder, outside `themes/`
entirely, and pointing `build-zed.mjs`'s read path there — `zed: install
dev extension` testing locally didn't catch this because it doesn't run
the same strict per-file validation the registry's CI does; a required
CI check failing on the PR was the first real signal.
