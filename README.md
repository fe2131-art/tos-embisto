# embisto for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for embisto 0.3.1,
packaged unmodified from the official upstream Docker image.
Official site: https://embisto.com
Help / documentation: https://github.com/pantafive/embisto
Source repository: https://github.com/fe2131-art/tos-embisto
Publisher: fe2131-art

## Package contents

The submitted package (`embisto-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `embisto-fe2131art.lang`, `embisto-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-embisto#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-embisto (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no telemetry or update checks, and it fetches no URL on its own: every outbound fetch is triggered by a preview request you (or an app you point at it) make, to the public URL in that request plus the oEmbed providers of the linked page (oembed.com provider list). The fetcher sends only a normal HTTP request for the page; private, loopback, link-local (cloud metadata), CGNAT, multicast and reserved addresses are refused at connect time, including on redirects, and bodies are capped at 5 MiB. Thumbnails stay off, so no image proxying happens. The internal listener on 127.0.0.1:9090 serves /metrics, the cache purge and /debug only inside the container and is never published. No login: anyone who can reach port 19218 can ask this NAS to fetch any public URL, so keep port 19218 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the embisto project. Healthcheck exemption: the distroless image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead (GET /healthz 200 {"status":"ok","version":"0.3.1"}, /openapi.json 200, /docs 200, restart still serves /healthz 200). The /healthz endpoint exists, but nothing inside the container can call it.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no telemetry or update checks, and it fetches no URL on its own: every outbound fetch is triggered by a preview request you (or an app you point at it) make, to the public URL in that request plus the oEmbed providers of the linked page (oembed.com provider list). The fetcher sends only a normal HTTP request for the page; private, loopback, link-local (cloud metadata), CGNAT, multicast and reserved addresses are refused at connect time, including on redirects, and bodies are capped at 5 MiB. Thumbnails stay off, so no image proxying happens. The internal listener on 127.0.0.1:9090 serves /metrics, the cache purge and /debug only inside the container and is never published. No login: anyone who can reach port 19218 can ask this NAS to fetch any public URL, so keep port 19218 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the embisto project.
