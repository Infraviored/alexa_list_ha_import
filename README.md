# Infraviored's Toolshed

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FInfraviored%2Fha-toolshed)

Home Assistant apps by Infraviored. Add the repository once with the button above,
then install any app from the store.

<sub>Manual route: **Settings → Apps → App Store → ⋮ → Repositories**, then paste
`https://github.com/Infraviored/ha-toolshed`.</sub>

## Apps

| | App | What it does |
|:-:|---|---|
| <img src="claude_at_home/icon.png" alt="" width="96" height="96"> | **[Claude at Home](claude_at_home/README.md)** | Claude Code in your sidebar, editing your real configuration. |
| <img src="alexa_shopping_list_scraper/icon.png" alt="" width="96" height="96"> | **[Alexa Shopping List Scraper](alexa_shopping_list_scraper/README.md)** | Imports your Alexa shopping list into Home Assistant. |

### Claude at Home

[<img src="claude_at_home/in-action.png" alt="Claude at Home in the Home Assistant sidebar" width="420">](claude_at_home/README.md)

A real session: Claude working through the Home Assistant sidebar. [More →](claude_at_home/README.md)

### Alexa Shopping List Scraper

[<img src="alexa_shopping_list_scraper/thumbnail.png" alt="Watch the demo video" width="420">](https://github.com/Infraviored/ha-toolshed/raw/main/alexa_shopping_list_scraper/demo.mp4)

Click the picture to watch the demo video. [More →](alexa_shopping_list_scraper/README.md)

## Also by me

**[Spoolbook](https://github.com/Infraviored/spoolbook)** is not an app but a HACS integration: Bambu Lab
spool management for Home Assistant (AMS overview, live usage, weighing, QR labels). It installs through HACS,
not through this repository.

## About this repository

An independent project. The Alexa Shopping List Scraper started long ago as a fork of
[thiagobruch/HA_Addons](https://github.com/thiagobruch/HA_Addons); it has since been rewritten and the
repository no longer belongs to that fork network. It was formerly named `alexa_list_ha_import`; old links
keep working.

Claude at Home's slug changed from `claude-at-home` to `claude_at_home` in 1.6.0: if you installed it before,
install it again from the store and uninstall the old copy (see its changelog).

---

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
