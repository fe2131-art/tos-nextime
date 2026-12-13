# nextime for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nextime 0.8.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DerKezorm/nextime
Help / documentation: https://github.com/DerKezorm/nextime
Source repository: https://github.com/fe2131-art/tos-nextime
Publisher: fe2131-art

## Package contents

The submitted package (`nextime-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nextime-fe2131art.lang`, `nextime-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nextime#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nextime (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: nextime sends no telemetry or analytics. By default it asks GitHub at most once a day whether a newer release exists (no calendar data is sent; untick the box on the setup page or switch it off on the About page), makes a plain HEAD request to api.github.com at most every five minutes to tell whether the server reaches the internet, sends the place text you type to the Photon address search at photon.komoot.io and draws the small place map from OpenStreetMap tiles (the operator can switch suggestions and maps off). The iPhone push relay is disabled in this package (NEXTIME_PUSH_RELAY empty). Everything else is off until you configure it: iCloud, Google and other CalDAV calendar sources, calendar subscriptions, OpenID Connect sign-in, SMTP mail, web push, API keys, the MCP server and connections to other nex apps; only then is the relevant data sent to the provider you chose. The web UI at http://<NAS>:18998/ is plain HTTP on a trusted LAN only; creating the first (operator) account needs the setup code generated into data/SETUP_CODE.txt in the app data folder, and CalDAV device sign-in answers over HTTPS only, so phones need a TLS reverse proxy in front.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: nextime sends no telemetry or analytics. By default it asks GitHub at most once a day whether a newer release exists (no calendar data is sent; untick the box on the setup page or switch it off on the About page), makes a plain HEAD request to api.github.com at most every five minutes to tell whether the server reaches the internet, sends the place text you type to the Photon address search at photon.komoot.io and draws the small place map from OpenStreetMap tiles (the operator can switch suggestions and maps off). The iPhone push relay is disabled in this package (NEXTIME_PUSH_RELAY empty). Everything else is off until you configure it: iCloud, Google and other CalDAV calendar sources, calendar subscriptions, OpenID Connect sign-in, SMTP mail, web push, API keys, the MCP server and connections to other nex apps; only then is the relevant data sent to the provider you chose. The web UI at http://<NAS>:18998/ is plain HTTP on a trusted LAN only; creating the first (operator) account needs the setup code generated into data/SETUP_CODE.txt in the app data folder, and CalDAV device sign-in answers over HTTPS only, so phones need a TLS reverse proxy in front.
