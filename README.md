# OJP IDE Releases

Official binary downloads for **OJP IDE** by [OJP Applications Ltd](https://ojpapps.com).

OJP IDE is proprietary desktop software for macOS, Windows and Linux. This
repository contains compiled installation packages, checksums and public notices
only. It does not contain the OJP IDE source code or its development history.

- Product page and installation guide: <https://ojpapps.com/ojp-ide/>
- Privacy policy: <https://ojpapps.com/ojp-ide/privacy>
- End-User Licence Agreement: <https://ojpapps.com/ojp-ide/eula>
- Security reports: see [SECURITY.md](SECURITY.md)
- Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- Software bill of materials: [sbom.cdx.json](sbom.cdx.json)

## Latest release: OJP IDE 1.3.1 (26 December 2026)

OJP IDE 1.3.1 implements the OJP Sovereign AI Ecosystem — **Powered by OJP Model.
OJP Models by default. External models by choice.** OJP Auto is the default
agent/model, verifies the signed OJP Model registry (`2026.12.26.2`) and routes
only to verified OJP Model-family deployments; external providers are disabled
by default and require explicit enablement, consent and allow-external policy,
and are never auto-selected or used as fallback.

1.3.1 fixes the 1.3.0 Windows NSIS installer crash (`0xC0000005`) by rebuilding
with electron-builder unified NSIS 1.2.1. macOS Universal/arm64/Intel packages
are Developer ID signed, notarized by Apple and stapled; Windows x64 NSIS is
unsigned (founder-approved); Linux AppImage/deb are OpenPGP signed and verified.

Release evidence (26 December 2026 UTC):

- 23/23 Vitest tests, typecheck and production build passed.
- macOS arm64/x64/Universal signed, notarised, stapled and Gatekeeper accepted;
  packaged smoke passed (version 1.3.1).
- Linux AppImage/deb built in native Ubuntu container, OpenPGP signed/verified
  (key fingerprint `ECD39471972E02C97FA953C9795F4FCD02840395`), smoke passed.
- Windows native validation passed in
  <https://github.com/obinnajohnphill/ojp-work-releases/actions/runs/52023589773>
  (Windows Server 2025 build 26100): installer exit 0, version `1.3.1.0`,
  title `OJP IDE`, embedded registry `2026.12.26.2` and OJP Vision entry in
  `app.asar`, cached registry `2026.12.26.2`, legacy and explicit-external
  profiles launched, Defender custom scan 0 threats, uninstall exit 0. Runner
  had antivirus enabled and real-time protection disabled by the hosted-runner
  platform. Windows installers remain unsigned under founder-approved policy.
- Auto-update check: packaged 1.3.1 checked the public GitHub release feed and
  reported up to date (latest 1.3.1). No newer release exists to exercise
  download/install. Version 1.2.0 lacks `app-update.yml`, so 1.2.0 users must
  install 1.3.1 manually once; auto-update applies from 1.3.1 onward.
- Immutable release note: the `BUILD-INFO.txt` asset attached to v1.3.1 was
  generated before the final native Windows run and says native validation was
  unavailable on the build host. The native run above supersedes that line;
  published release assets were not modified.
- Limits: OJP IDE has no image-input UI; OJP Vision 0.1.0 is verified on macOS
  arm64 in OJP AI Platform 1.2.0; no OJP-managed hosted inference service
  exists; independent legal/tax review remains outstanding.

See the v1.3.1 GitHub release assets, `SHA256SUMS.txt`,
`SHA256SUMS-linux.txt(.asc)`, `BUILD-INFO.txt` and `sbom.cdx.json` (subject to
the immutable `BUILD-INFO.txt` note above).

![OJP IDE workspace in OJP Midnight](screenshots/01-workspace-dark.png)

![Review-before-apply coding agent](screenshots/03-agent-review.png)

![Full-width integrated terminal](screenshots/05-terminal.png)

## Download OJP IDE 1.3.1

All files are attached to the [v1.3.1 release](https://github.com/obinnajohnphill/ojp-ide-releases/releases/tag/v1.3.1).

| Platform | File | Notes |
| --- | --- | --- |
| macOS Universal | [OJP-IDE-1.3.1-universal.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-1.3.1-universal.dmg) | Recommended · Apple Silicon + Intel |
| macOS Apple Silicon | [OJP-IDE-1.3.1-arm64.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-1.3.1-arm64.dmg) | arm64 |
| macOS Intel | [OJP-IDE-1.3.1-x64.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-1.3.1-x64.dmg) | x86_64 |
| Windows x64 | [OJP-IDE-Setup-1.3.1-x64.exe](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-Setup-1.3.1-x64.exe) | NSIS installer; unsigned |
| Linux x64 | [OJP-IDE-1.3.1-x86_64.AppImage](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-1.3.1-x86_64.AppImage) | `chmod +x`, then run; GPG signed |
| Linux x64 (Debian/Ubuntu) | [OJP-IDE-1.3.1-amd64.deb](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.3.1/OJP-IDE-1.3.1-amd64.deb) | `sudo apt install ./OJP-IDE-1.3.1-amd64.deb`; GPG signed |

macOS ZIP archives and the Linux signatures are available on the same release.
Verify downloads against `SHA256SUMS.txt` and the signing notes in
`BUILD-INFO.txt` (with the immutable note above) and `LINUX-SIGNING.md`.

## Install notes

- **macOS:** open the DMG and drag **OJP IDE** into **Applications**. The macOS
  builds are Developer ID signed, notarized and stapled by Apple.
- **Windows:** run `OJP-IDE-Setup-1.3.1-x64.exe` (or use the ZIP/portable
  edition). It is unsigned, so SmartScreen may warn; never disable Windows
  security protections. 1.3.0 users must install 1.3.1 manually because 1.3.0
  lacked the auto-update configuration.
- **Linux:** run the AppImage after `chmod +x`, or install the `.deb` with
  `apt`. Verify the `.asc` signatures before installing.

## Plans

The Free edition is available now. Professional, Team and Enterprise licensing
is being prepared through the shared OJP Licensing service.

- Free: core editor, terminal, Git, language intelligence and BYOK AI.
- Professional: advanced multi-file agents and repository-wide context.
- Team and Enterprise: enquiry-led while team administration, shared workflows,
  SSO and offline enterprise licensing are completed.

Prices and current availability: <https://ojpapps.com/ojp-ide/#pricing>.

## Own your code. Licence the IDE.

You own your projects and source code. OJP IDE itself remains proprietary to OJP
Applications Ltd. Installation and use are governed by the OJP IDE EULA. You may
not redistribute, resell or republish the application or its implementation
without written permission.

## AI provider independence

OJP IDE defaults to OJP Auto over local verified OJP Model-family deployments on
the OJP AI Engine. External providers using your own API key (OpenAI, Anthropic
Claude, Google Gemini, OpenRouter, DeepSeek or a custom OpenAI-compatible
endpoint) are disabled by default and require explicit enablement, per-provider
consent and allow-external policy; they are never auto-selected or used as
fallback. Third-party inference charges are separate from any OJP IDE licence.
OJP does not embed shared production API keys in the app.

## Support

- Website: <https://ojpapps.com>
- Contact: <https://ojpapps.com/contact.html>
- Email: <hello@ojpapps.com>

© 2026 OJP Applications Ltd. All rights reserved. OJP IDE is proprietary
software. Third-party components retain their own licences; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
