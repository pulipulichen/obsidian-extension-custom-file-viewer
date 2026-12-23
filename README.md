# 'Custom File Viewer' Plugin

A plugin for [Obsidian](https://obsidian.md) that allows you to open non-markdown files using custom external applications, based on file extensions.

## Features

- Automatically opens files (e.g., `.py`, `.sh`, `.yaml`, etc.) with the application you specify.
- Configurable mapping of file extensions to application paths.
- Separate default app for all unmapped extensions.
- Optional ignore list for specific file types (e.g., `.md`, `.base`, images, video).
- Optional **Block opening non-ignored files** setting under Default application; when enabled, non-ignored files are blocked instead of opening in Obsidian or an external app. The setting defaults to off.
- Seamless integration into the Obsidian file explorer — just click a file, and it opens in your external app.

## Installation

### Install with BRAT

Add this repository in BRAT (Add beta plugin):

`https://github.com/pulipulichen/obsidian-extension-custom-file-viewer`

### Manual installation

Download `main.js`, `manifest.json` and `styles.css` from [Releases](https://github.com/pulipulichen/obsidian-extension-custom-file-viewer/releases) (or build locally). Copy them into your vault's `.obsidian/plugins/custom-file-viewer/` folder and enable the plugin in Obsidian → Settings → Community Plugins.

## Build Instructions

If you're modifying the source:

```bash
npm install
npm run build
```
