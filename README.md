# Infraviored's Toolshed

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FInfraviored%2Fha-toolshed)

Home Assistant add-ons by Infraviored. Add the repository once with the button above,
then install any add-on from the store.

<sub>Manual route: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, then paste
`https://github.com/Infraviored/ha-toolshed`.</sub>

## Add-ons

| | Add-on | What it does |
|:-:|---|---|
| <img src="claude-at-home/icon.png" alt="" width="96" height="96"> | **[Claude at Home](claude-at-home/README.md)** | Claude Code in your sidebar, editing your real configuration. |
| <img src="alexa_shopping_list_scraper/icon.png" alt="" width="96" height="96"> | **[Alexa Shopping List Scraper](alexa_shopping_list_scraper/README.md)** | Imports your Alexa shopping list into Home Assistant. |

### Claude at Home

[<img src="claude-at-home/in-action.png" alt="Claude at Home in the Home Assistant sidebar" width="420">](claude-at-home/README.md)

A real session: Claude working through the Home Assistant sidebar. [More →](claude-at-home/README.md)

### Alexa Shopping List Scraper

[<img src="alexa_shopping_list_scraper/thumbnail.png" alt="Watch the demo video" width="420">](https://github.com/Infraviored/ha-toolshed/raw/main/alexa_shopping_list_scraper/demo.mp4)

Click the picture to watch the demo video. [More →](alexa_shopping_list_scraper/README.md)

## Also by me

**[Spoolbook](https://github.com/Infraviored/spoolbook)** is not an add-on but a HACS integration: Bambu Lab
spool management for Home Assistant (AMS overview, live usage, weighing, QR labels). It installs through HACS,
not through this repository.

## About This Repository

The Alexa Shopping List Scraper started as a fork of
[thiagobruch/HA_Addons](https://github.com/thiagobruch/HA_Addons) and has since been
changed a lot. This repository was formerly named `alexa_list_ha_import`; old links keep working.

---

  ![Supports aarch64 Architecture][aarch64-shield]
  ![Supports amd64 Architecture][amd64-shield]
  ![Supports armhf Architecture][armhf-shield]
  ![Supports armv7 Architecture][armv7-shield]
  ![Supports i386 Architecture][i386-shield]

---

<!--
Developer Notes:
- While developing, comment out the 'image' key from 'example/config.yaml' to make the supervisor build the addon. Remember to re-enable it before pushing changes.
- When merging to the 'main' branch, a new build will be triggered. Ensure the 'version' in 'config.yaml' and the 'CHANGELOG.md' are updated.
- The first build might require setting the image configuration on the GitHub container registry to public and adjusting GitHub Actions permissions (Settings > Actions > General > Workflow > Read & Write).
- Adjust the 'image' key in 'config.yaml' to point to your username.
- The 'slug' key in 'config.yaml' should match the add-on's directory name.
- Update all keys/URLs pointing to the original repository to your fork.
- Share your repository on the Home Assistant forums!
-->

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
