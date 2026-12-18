# scrmux for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for scrmux 2.6.7,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/scrmux/scrmux
Help / documentation: https://github.com/scrmux/scrmux
Source repository: https://github.com/fe2131-art/tos-scrmux
Publisher: fe2131-art

## Package contents

The submitted package (`scrmux-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `scrmux-fe2131art.lang`, `scrmux-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-scrmux#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-scrmux (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: WebRTC sessions use Google STUN (stun.l.google.com:19302) for NAT traversal. Android targets are user-paired LAN devices only; adb is preinstalled, so its Google download fallback is not used. OCR translation downloads an ONNX model on first use. The plugin store fetches user-chosen plugins from GitHub. The built-in MCP server (/mcp, Bearer mcp_secret) talks only to a user-configured LLM endpoint. Sunshine/VNC connect only to user-configured LAN hosts. No telemetry or update check. Bridge mode: the WebRTC UDP media range (51200-51210) and mDNS device discovery are not available, so live streaming and automatic discovery may be limited; the web UI itself works over the published port.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: WebRTC sessions use Google STUN (stun.l.google.com:19302) for NAT traversal. Android targets are user-paired LAN devices only; adb is preinstalled, so its Google download fallback is not used. OCR translation downloads an ONNX model on first use. The plugin store fetches user-chosen plugins from GitHub. The built-in MCP server (/mcp, Bearer mcp_secret) talks only to a user-configured LLM endpoint. Sunshine/VNC connect only to user-configured LAN hosts. No telemetry or update check. Bridge mode: the WebRTC UDP media range (51200-51210) and mDNS device discovery are not available, so live streaming and automatic discovery may be limited; the web UI itself works over the published port.
