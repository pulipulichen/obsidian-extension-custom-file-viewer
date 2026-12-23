# Changelog

## 1.0.2 — 2026-12-23

- #2: Change **Block opening non-ignored files** to enabled by default.
- Upgrade settings schema to version 2. Existing version 1 installations are migrated to enabled once; after migration, explicitly disabling the toggle remains preserved.
- Expand regression coverage to verify the new-install default and one-time migration behavior.
- Build and publication verified in [Actions run 51229950365](https://github.com/pulipulichen/obsidian-extension-custom-file-viewer/actions/runs/51229950365) from commit `0ea05305abc65bb6c6d52cb4e620e2d9bc236700`: TypeScript/esbuild build succeeded, all 5 regression tests passed, and release publication succeeded. Verified uploaded assets: `main.js` (4780 bytes), `manifest.json` (287 bytes), and `styles.css` (321 bytes). Live Obsidian UI and BRAT installation testing are not yet performed.

Release: https://github.com/pulipulichen/obsidian-extension-custom-file-viewer/releases/tag/1.0.2


## 1.0.1 — 2026-12-23

- #1: Include `base` in the default ignored extensions. Migrate existing settings once by adding `base` if absent, preserving custom entries and application settings.
- #2: Add a persisted **Block opening non-ignored files** toggle below Default application, off by default. When enabled, file-explorer clicks for non-ignored files are stopped before external applications or Obsidian handle them; ignored file types are unaffected.
- Add automated regression tests for settings migration and file-explorer click behavior.
- Add a master-branch GitHub Actions build, test and release workflow. It publishes the BRAT assets `main.js`, `manifest.json`, and `styles.css` with matching version tag `1.0.1`. No Actions build artifacts are uploaded.
- Previous repository state: no workflows or published releases. Build and publication verified in [Actions run 51229463340](https://github.com/pulipulichen/obsidian-extension-custom-file-viewer/actions/runs/51229463340) from commit `55e0674488216e8635605f5d1288bbf46504f742`: TypeScript/esbuild build succeeded, all 4 regression tests passed, and release publication succeeded. Verified uploaded assets: `main.js` (4708 bytes), `manifest.json` (287 bytes), `styles.css` (321 bytes). Existing npm dependency and Actions runtime deprecation warnings did not prevent the build. Live Obsidian UI and BRAT installation testing are not yet performed.

Release: https://github.com/pulipulichen/obsidian-extension-custom-file-viewer/releases/tag/1.0.1
