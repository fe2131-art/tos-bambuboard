# bambuboard for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bambuboard 3.3.5,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/t0nyz0/BambuBoard
Help / documentation: https://github.com/t0nyz0/BambuBoard
Source repository: https://github.com/fe2131-art/tos-bambuboard
Publisher: fe2131-art

## Package contents

The submitted package (`bambuboard-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bambuboard-fe2131art.lang`, `bambuboard-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-bambuboard#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-bambuboard (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: in LAN operation the server only connects to your own Bambu Lab printer on your local network (telemetry, camera and G-code file access) and nothing is sent to the internet. Bambu Cloud sign-in is off by default and stays off until you sign in in Setup; only then is your account token sent to api.bambulab.com and bambulab.com to fetch MakerWorld profile and model-image widgets. YouTube streaming is off until you paste your own stream key on the Live page and start it; only then is the overlay sent to YouTube over encrypted RTMPS, and the key is kept in memory only. No telemetry or update check is sent. BambuBoard has no app login, so anyone who can reach port 19065 can watch the printer camera, see the printer IP address and serial number and change settings; keep it on a trusted LAN only and never expose the port directly to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: in LAN operation the server only connects to your own Bambu Lab printer on your local network (telemetry, camera and G-code file access) and nothing is sent to the internet. Bambu Cloud sign-in is off by default and stays off until you sign in in Setup; only then is your account token sent to api.bambulab.com and bambulab.com to fetch MakerWorld profile and model-image widgets. YouTube streaming is off until you paste your own stream key on the Live page and start it; only then is the overlay sent to YouTube over encrypted RTMPS, and the key is kept in memory only. No telemetry or update check is sent. BambuBoard has no app login, so anyone who can reach port 19065 can watch the printer camera, see the printer IP address and serial number and change settings; keep it on a trusted LAN only and never expose the port directly to the internet.
