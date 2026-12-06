# Vetra Theme 1.1.2 validation

## Automated environment

- Node.js 22 for Vite and package tests.
- PHP 8.4 for syntax and appearance/security checks.
- GitHub Actions on Ubuntu.
- Chrome/Chromium for optional browser regression scripts.

Automated tests must never run against a production panel.

## Checks included in CI

| Area | Coverage |
| --- | --- |
| Manifest | Theme category, API 1, panels, namespace, class, identity, and version alignment |
| Integration boundaries | `HasTheme` methods, no global layout overrides, scoped hooks, no remote CSS imports, settings authorization |
| Appearance | Defaults, normalization, ranges, safe paths, CSS generation, UTF-8 notice limit |
| Localization | Matching English and Spanish top-level translation keys |
| Assets | Compiled ambient, terminal, resource-card, power-group, and accessibility rules |
| Documentation | Required guides and five screenshots present |
| Packaging | Single root, no `meta`, no development dependencies or secrets, deterministic metadata |
| PHP | Syntax check for `src`, `config`, `lang`, and `tests` |

Full live-panel integration on rc.5 remains pending; the checks below describe automated coverage or staging scripts, not a completed live installation.

## Browser scripts available for staging

The scripts under `tests/browser*.mjs` verify, on a disposable English-locale QA panel:

- Settings save, reload, and reset.
- PNG, GIF, WebP, and sanitized SVG uploads.
- Persistent background route, MIME, `nosniff`, and byte preservation for raster files.
- Safe Markdown output and two-list-item rendering.
- 20 px or greater notice/topbar separation.
- No horizontal overflow at 390 px.
- Separate borders on six server resource cards and no outer group frame.
- Native console visibility and light/dark mode switching.
- Palette persistence across `admin`, `app`, and `server` layouts.

They require `VETRA_URL`, `VETRA_EMAIL`, `VETRA_PASSWORD`, and optionally `VETRA_SERVER_PATH` and `VETRA_CHROME`. Generated sessions, HTML, reports, and screenshots belong in `test-results`, which is excluded from release packages.

## Security assertions

- Reject remote paths, traversal, queries, fragments, unsafe characters, and CSS injection.
- Enforce 5 MB and raster dimension limits.
- Reject DTDs, entities, scripts, events, styles, images, links, and remote references in SVG.
- Remove raw HTML, images, and unsafe schemes from Markdown.
- Roll back a newly stored file when settings persistence fails.
- No direct SQL, migrations, telemetry, process execution, permission changes, or core writes.

## Pending release verification

- Pelican rc.5 signed-in devices and required 2FA setup.
- Schedule frequency selector, delayed file-manager loading, and Monaco dark/light theme.
- Mobile console touch scrolling, native server actions, and node-restricted permissions.

- Fresh install, update, disable, uninstall, and safe-mode recovery on a clean staging panel.
- Full Firefox and Safari review.
- Pelican versions other than `1.0.0-rc.5`.
- Switcher coexistence (another theme, default, forced, none, and per-user selection) on a live staging panel.
- Broad compatibility matrix with plugins that replace navigation, console, tables, or widgets.
- External accessibility and security audits.
- Destructive native file and power operations under multiple subuser policies.
- Long-running WebSocket, chart, and terminal sessions.
- Pelican Hub submission review.

## Release criterion

Version 1.1.2 targets the exact Pelican version declared in `plugin.json`. Release notes must keep the pending validation items above visible.
