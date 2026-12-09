# Release process

## Prepare

1. Keep `plugin.json`, `package.json`, and `package-lock.json` on the same semantic version.
2. Update `CHANGELOG.md` and affected documentation in English.
3. Confirm `plugin.json` uses ID `vetra-theme`, name `Vetra Theme`, category `theme`, API 1, supported panels, exact tested Pelican version, and the Pelican Hub update URL.
4. Confirm English and Spanish translation key structures match.
5. Build and validate:

```bash
npm ci
npm run build
npm test
php tests/appearance.php
python scripts/package.py --repository BernyCampos/VetraTheme
```

Validate PHP syntax for all PHP files under `src`, `config`, `lang`, and `tests`.

## Artifacts

- `vetra-theme-VERSION.zip` — installable package.
- `vetra-theme-VERSION-source.zip` — source, tests, and workflow.
- `SHA256SUMS` — SHA-256 values for both ZIPs.
- `update.json` — release feed generated when `--repository` is present.

The installable ZIP must contain one `vetra-theme/` root, `plugin.json` without `meta`, compiled assets, documentation, and the GPL license. It must exclude secrets, `node_modules`, QA sessions, test results, and user backgrounds.

Build twice and compare the installable SHA-256 value. The packaging script fixes entry ordering, timestamps, and permissions to support reproducibility.

## GitHub Release

1. Commit only reviewed source and generated `dist/vetra.css`; do not commit local credentials or test results.
2. Push and wait for **Validate and package** to pass.
3. Tag `vVERSION` from the exact reviewed commit.
4. Create a release titled `Vetra Theme VERSION`.
5. Upload both ZIPs, `SHA256SUMS`, and `update.json`.
6. Publish notes based on the version requirements, limitations, and security behavior.

## Update feed

`plugin.json` declares the configured Pelican Hub endpoint:

```text
https://pelican.dev/plugins/vetra-theme/update.json
```

The repository release artifact `update.json` maps the exact Pelican version to the release download and SHA-256 checksum. It is generated for release verification; Pelican uses the manifest endpoint declared by the plugin.

## Pelican Hub submission

- Use category **Theme**.
- Submit the exact commit that passed CI.
- Use the English listing in [PELICAN_HUB.md](PELICAN_HUB.md).
- Upload the installable ZIP and five supplied screenshots.
- Declare GPL-3.0-only, supported Pelican version, support channel, limitations, and privacy behavior.
- State that Spanish is a panel-locale translation, not the source language.
- Confirm no telemetry, direct SQL, migrations, obfuscation, or hidden remote calls.

Publication requirements can change. Recheck the [Pelican plugin documentation](https://pelican.dev/docs/panel/advanced/plugins/) and [Pelican Hub terms](https://hub.pelican.dev/tos) before submission.

## Checklist

- [ ] English code, metadata, tests, documentation, and listing.
- [ ] Spanish limited to `lang/es` runtime translation.
- [ ] `npm run build`, `npm test`, PHP syntax, and appearance tests pass.
- [ ] Installable and source ZIP contents reviewed.
- [ ] Reproducible ZIP hashes confirmed.
- [ ] Clean staging installation, update, and removal verified.
- [ ] All five screenshots match the current Vetra Theme name.
- [ ] GitHub Actions green on the submitted commit.
- [ ] Hub submission points to the new commit.

## Vetra Theme v1.1.3 — Pelican 1.x

**Panel constraint:** `^1.0.0`; plugin API 1. Generate `vetra-theme-1.1.3.zip` and the source archive; verify checksums and automated tests. The version-specific workflow runs on changes to its own workflow file on main or by manual dispatch on main. Live 1.0.0 and later minor version verification remains pending. Use v1.1.2 on rc.5. Pelican Hub publication is separate.

## Vetra Theme v1.1.2 — Pelican rc.5 (6 December 2026)

**Pelican Panel:** `1.0.0-rc.5` exactly; plugin API 1; panels `admin`, `app`, `server`.

The upstream HasTheme, HasPluginSettings, ThemeService and EnvironmentWriterTrait sources match rc.4 exactly. Existing native active-theme hooks, CSS, settings persistence, backgrounds and notices remain unchanged. No core changes or migrations.

Generate `vetra-theme-1.1.2.zip` and `vetra-theme-1.1.2-source.zip` with the repository builder and verify checksums. The v1.1.2 release workflow requires **manual dispatch**. Updating Pelican Hub's hosted update feed is a separate publication step.

**Live rc.5 tests still pending:** signed-in devices and Filament 2FA, schedule picker, asynchronous file list, Monaco light/dark mode, mobile console touch scrolling, node-restricted admins, server permissions, theme switching, background uploads and install/update/uninstall. Prior screenshots are not rc.5 verification. Keep Vetra v1.1.1 for rc.4 and v1.1.0 for rc.3.

## Vetra Theme v1.1.1 — Pelican rc.4

The current release targets Pelican Panel `1.0.0-rc.4` exactly. The plugin class, design CSS, persisted settings, upload limits, and render hooks remain unchanged from v1.1.0; this update adjusts the strict compatibility declaration and release/test metadata. Pelican rc.3 users should retain v1.1.0; rc.2 users should retain v1.0.1. The official four-method theme contract is unchanged in rc.4. Automated Vite, PHP, appearance, package and archive tests are required; live admin/app/server, native theme switching, and update/install/remove checks remain pending.
