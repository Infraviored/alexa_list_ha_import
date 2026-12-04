# Infraviored's Toolshed

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FInfraviored%2Fha-toolshed)

Home Assistant add-ons for the smart home tinkerer. Add this repository once
(button above, or **Settings → Add-ons → Add-on Store → ⋮ → Repositories** with
`https://github.com/Infraviored/ha-toolshed`) and every add-on below shows up in the store.

## Add-ons

<table style="border: none; border-collapse: collapse;">
  <tr>
    <td style="border: none; padding-right: 15px;"><img src="claude-at-home/logo.png" alt="Claude at Home Logo" width="128" height="128"></td>
    <td style="border: none; vertical-align: top;"><strong><a href="claude-at-home/README.md">Claude at Home</a></strong><br>Claude Code inside Home Assistant: a persistent session in your sidebar that reads and edits your real configuration.</td>
  </tr>
  <tr>
    <td style="border: none; padding-right: 15px;"><img src="alexa_shopping_list_scraper/logo.png" alt="Alexa Shopping List Scraper Logo" width="128" height="128"></td>
    <td style="border: none; vertical-align: top;"><strong><a href="alexa_shopping_list_scraper/README.md">Alexa Shopping List Scraper</a></strong><br>Imports your Alexa shopping list into Home Assistant.</td>
  </tr>
</table>

[![Watch Demo Video](alexa_shopping_list_scraper/thumbnail.png)](https://github.com/Infraviored/ha-toolshed/raw/main/alexa_shopping_list_scraper/demo.mp4)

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
