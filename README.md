<div align="center">

# 🛰️ MediaSphere Observatory

**The official plugin catalog (marketplace) for [MediaSphere](https://github.com/Media-sphere/MediaSphereWS).**

<p align="center">
  <a href="https://github.com/Media-sphere/MediaSphereWS"><img src="https://img.shields.io/badge/Server-MediaSphereWS-06B6D4" alt="MediaSphere" /></a> <a href="almanac.json"><img src="https://img.shields.io/badge/Catalog-almanac.json-512BD4" alt="Format" /></a>
</p>

**English** · [Français](README.fr.md)

</div>

---

## ✨ What is the Observatory?

**Observatory** is the plugin repository (*Almanac*) consumed by **[MediaSphere](https://github.com/Media-sphere/MediaSphereWS)** to discover, deploy, update, and manage modular **Source** and **Debrider** plugins (*Probes*) directly from the web UI.

Whenever a new plugin version is built and released in `MediaSphereWS`, the CI pipeline automatically packages the plugin `.zip` archive and updates `almanac.json` in this repository.

---

## 🔗 Almanac URL

MediaSphere uses this Observatory by default:

```text
https://raw.githubusercontent.com/Media-sphere/Observatory/master/almanac.json
```

You can manage or add additional custom Observatory URLs inside MediaSphere under **Settings → Observatory**.

---

## 📁 Repository Structure

```text
Observatory/
├── almanac.json                                   # Master catalog indexed by MediaSphere
└── probes/
    ├── Sources/
    │   └── <PluginId>/
    │       ├── logo.png                           # Optional probe icon displayed in Observatory UI
    │       └── <Version>/
    │           └── <PluginId>.zip                 # Compiled plugin package (excluding MediaSphereCore.dll)
    └── Debriders/
        └── <PluginId>/
            ├── logo.png
            └── <Version>/
                └── <PluginId>.zip
```

### `almanac.json` Schema

Each entry in `almanac.json` describes a probe and its published versions, including server compatibility (`minServerVersion`) and deprecation flags:

```json
[
  {
    "id": "LibGenSourcePlugin",
    "name": "LibGen",
    "description": "Library Genesis book source plugin.",
    "type": "Sources",
    "latestVersion": "1.0.0",
    "versions": [
      {
        "version": "1.0.0",
        "minServerVersion": "1.7.0",
        "releaseDate": "2026-12-18T00:00:00Z",
        "deprecated": false
      }
    ]
  }
]
```

MediaSphere automatically filters versions against its running server version and notifies you in the **Observatory** tab whenever a compatible update is available.

---

## 🏠 Hosting a Private Observatory

You can create your own GitHub repository (or static HTTP server) following the exact structure above (`almanac.json` + `probes/...`) and add your `almanac.json` URL in **MediaSphere → Settings → Observatory** to distribute private or custom plugins.
