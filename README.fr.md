<div align="center">

# 🛰️ MediaSphere Observatory

**Le catalogue officiel de plugins (*marketplace*) pour [MediaSphere](https://github.com/Media-sphere/MediaSphereWS).**

<p align="center">
  <a href="https://github.com/Media-sphere/MediaSphereWS"><img src="https://img.shields.io/badge/Serveur-MediaSphereWS-06B6D4" alt="MediaSphere" /></a> <a href="almanac.json"><img src="https://img.shields.io/badge/Catalogue-almanac.json-512BD4" alt="Format" /></a>
</p>

[English](README.md) · **Français**

</div>

---

## ✨ Qu'est-ce que l'Observatory ?

**Observatory** est le dépôt de plugins (*Almanac*) utilisé par **[MediaSphere](https://github.com/Media-sphere/MediaSphereWS)** pour découvrir, installer, mettre à jour et gérer des plugins modulaires **Sources** et **Débrideurs** (*Probes*) directement depuis l'interface web.

À chaque nouvelle version d'un plugin publiée dans `MediaSphereWS`, la pipeline CI package automatiquement l'archive `.zip` du plugin et met à jour `almanac.json` dans ce dépôt.

---

## 🔗 URL de l'Almanac

MediaSphere utilise cet Observatory par défaut :

```text
https://raw.githubusercontent.com/Media-sphere/Observatory/master/almanac.json
```

Vous pouvez gérer ou ajouter d'autres URLs d'Observatory dans MediaSphere via **Settings → Observatory**.

---

## 📁 Structure du dépôt

```text
Observatory/
├── almanac.json                                   # Catalogue principal indexé par MediaSphere
└── probes/
    ├── Sources/
    │   └── <PluginId>/
    │       ├── logo.png                           # Icône optionnelle affichée dans l'UI Observatory
    │       └── <Version>/
    │           └── <PluginId>.zip                 # Archive compilée du plugin (sans MediaSphereCore.dll)
    └── Debriders/
        └── <PluginId>/
            ├── logo.png
            └── <Version>/
                └── <PluginId>.zip
```

### Format de `almanac.json`

Chaque entrée de `almanac.json` décrit un plugin et ses versions publiées, avec la version minimale du serveur (`minServerVersion`) et le statut de dépréciation (`deprecated`) :

```json
[
  {
    "id": "LibGenSourcePlugin",
    "name": "LibGen",
    "description": "Plugin source Library Genesis pour les livres.",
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

MediaSphere filtre automatiquement les versions compatibles avec votre version du serveur et vous notifie dans l'onglet **Observatory** dès qu'une mise à jour compatible est disponible.

---

## 🏠 Héberger un Observatory privé

Vous pouvez créer votre propre dépôt GitHub (ou serveur HTTP statique) en respectant la structure ci-dessus (`almanac.json` + `probes/...`), puis ajouter l'URL de votre `almanac.json` dans **MediaSphere → Settings → Observatory** pour distribuer vos plugins privés ou personnalisés.
