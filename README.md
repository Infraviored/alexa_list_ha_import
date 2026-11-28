# Home Assistant Add-ons by Infraviored

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FInfraviored%2Falexa_list_ha_import)

## About This Repository

This is a personal collection of Home Assistant Add-ons. This repository is a fork of [thiagobruch/HA_Addons](https://github.com/thiagobruch/HA_Addons) and contains personal modifications and fixes.

## Add-ons

This repository currently contains the following add-on:

<table style="border: none; border-collapse: collapse;">
  <tr>
    <td style="border: none; padding-right: 15px;"><img src="alexa_shopping_list_scraper/logo.png" alt="Alexa Shopping List Scraper Logo" width="128" height="128"></td>
    <td style="border: none; vertical-align: top;"><strong><a href="https://github.com/Infraviored/alexa_list_ha_import/tree/main/alexa_shopping_list_scraper/README.md">Alexa Shopping List Scraper</a></strong></td>
  </tr>
</table>

[![Watch Demo Video](alexa_shopping_list_scraper/thumbnail.png)](https://github.com/Infraviored/alexa_list_ha_import/raw/main/alexa_shopping_list_scraper/demo.mp4)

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
