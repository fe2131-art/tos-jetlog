# jetlog for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for jetlog 1.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/pbogre/jetlog
Help / documentation: https://github.com/pbogre/jetlog
Source repository: https://github.com/fe2131-art/tos-jetlog
Publisher: fe2131-art

## Package contents

The submitted package (`jetlog-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `jetlog-fe2131art.lang`, `jetlog-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-jetlog#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-jetlog (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: when you use automatic flight fetching, the flight number / callsign you entered is sent to the adsbdb API (api.adsbdb.com) by your browser and by this container to look up the route; airport and airline reference data is bundled in the image and no other data is sent anywhere. Root-start exemption: the wrapper must generate the secret key and initial password, seed the first admin user and chown the app data folder, then drops to user 1000 with gosu for Jetlog itself; the image declares no user and would otherwise run as root

## Licence

Upstream licence: GPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: when you use automatic flight fetching, the flight number / callsign you entered is sent to the adsbdb API (api.adsbdb.com) by your browser and by this container to look up the route; airport and airline reference data is bundled in the image and no other data is sent anywhere.
