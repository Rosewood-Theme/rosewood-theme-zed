<h2 align="center">
  <img src="images/rosewood-theme-icon.png" width="80" /><br/><br/>
  Rosewood Theme
</h2>

<p align="center">
  <a href="https://rosewoodtheme.com/"><img src="images/chips/website.png" width="103" height="32" /></a>&nbsp;&nbsp;<a href="#variants"><img src="images/chips/variants.png" width="110" height="32" /></a>&nbsp;&nbsp;<a href="#install"><img src="images/chips/install.png" width="103" height="32" /></a>
</p>

<p align="center"><em>A color theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.</em></p>

A family of 6 original color palettes — three dark (Rosewood, Spruce, Mahogany), three light (Aspen, Birch, Maple) — all mapped onto one shared semantic color role structure, so every variant is built the same way and reasons about contrast and emphasis the same way.

This theme uses **sparse strong color to highlight what is actually meaningful**:
- function definitions, function calls, class names, and constants are highlighted;
- variables, attributes, and parameters are neutral (the equivalent of plain text);
- code keywords, code "punctuation," and comments recede visually.

Visit our [website](https://rosewoodtheme.com/) to read more about the rationale behind this color theme, the full semantic color role structure, and a guide for porting this palette to another editor.

## Variants

**Rosewood**
![Rosewood variant](screenshots/rosewood.png)

**Spruce**
![Spruce variant](screenshots/spruce.png)

**Mahogany**
![Mahogany variant](screenshots/mahogany.png)

**Aspen**
![Aspen variant](screenshots/aspen.png)

**Birch**
![Birch variant](screenshots/birch.png)

**Maple**
![Maple variant](screenshots/maple.png)

## Install

Via the Zed extension registry: open the command palette → **zed: extensions** → search for "Rosewood Theme" (submitted, pending review).

Or install manually, as a local theme:

```sh
mkdir -p ~/.config/zed/themes
ln -s "$(pwd)/themes/rosewood.json" ~/.config/zed/themes/
ln -s "$(pwd)/themes/spruce.json" ~/.config/zed/themes/
ln -s "$(pwd)/themes/mahogany.json" ~/.config/zed/themes/
```

Then in Zed: command palette → **theme selector: toggle**, and search "Rosewood" — all 6 variants (3 families, a dark/light pair each) show up as `Rosewood · Dark`, `Rosewood Aspen · Light`, `Rosewood Spruce · Dark`, `Rosewood Birch · Light`, `Rosewood Mahogany · Dark`, `Rosewood Maple · Light`.

## Developing

This repo holds only what Zed's extension packaging needs — `extension.toml` and the generated theme-family JSON files under `themes/`.

The palette (`pinecone.config.js`) and the generator script that produces these files both live in the
[head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes
its output into this repo (expects this repo checked out as a sibling
directory). See that repo's README for how to regenerate.

`theme-template/_pinecone-zed-theme-template.json` is the source template
the generator fills in — kept out of `themes/` on purpose, since Zed's own
extension packaging treats every `.json` file under `themes/` as a theme
file to validate, and this template isn't one on its own. Don't hand-edit
the generated `themes/<family>.json` files, since a rebuild overwrites
them.

Each family file pairs a dark variant with its light counterpart (e.g.
`rosewood.json` holds both Rosewood and Aspen), matching how Zed's own
bundled themes (like "One") group a dark/light pair under one theme
family, rather than one file per variant the way the Sublime and JetBrains
ports do.

## License

MIT — see [LICENSE](LICENSE).
