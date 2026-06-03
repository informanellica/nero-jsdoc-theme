# nero-jsdoc-theme

Shared JSDoc theme for **Nero / informanellica** projects. A fork of
[clean-jsdoc-theme](https://github.com/ankitskvmdam/clean-jsdoc-theme) (MIT),
vendored into each app as the `nero_modules/jsdoc-theme` submodule and selected
via `jsdoc.json` (`"opts": { "template": "./nero_modules/jsdoc-theme" }`).

## Changes from upstream

- **Functions are listed in the sidebar.** Upstream computed each module's child
  functions but the sidebar template never rendered them. The sidebar now nests
  every documented function under its module, and a top-level **Functions**
  section lists them all flat.
- **Fixed the member query.** `buildSidebarMembers()` queried
  `inherited: { '!is': false }`, which dropped every function that has no
  `inherited` field (i.e. all normal functions). It now only constrains on
  `inherited` when `exclude_inherited` is set.
- **Sidebar sections open by default**, so functions are visible without
  expanding each section first.

These live in `publish.js`, `tmpl/sidebar-items.tmpl`,
`clean-jsdoc-theme-defaults.js`, and `static/styles/clean-jsdoc-theme-base.css`.

## Usage

```jsonc
// jsdoc.json
{
  "opts": { "template": "./nero_modules/jsdoc-theme" },
  "templates": { "default": { "outputSourceFiles": false } }
}
```

Install the theme's runtime dependencies once (`npm install --omit=dev` in this
directory) before generating docs.

## License

MIT. Includes and builds on clean-jsdoc-theme by Ankit Kumar and contributors —
see `LICENSE`.
