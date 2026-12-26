# OJP IDE Releases

Public distribution repository for OJP Applications Ltd desktop releases.

## Latest release: OJP IDE 1.3.1 (26 December 2026)

OJP IDE 1.3.1 fixes the 1.3.0 Windows installer crash and implements the OJP Sovereign AI Ecosystem: **Powered by OJP Model.
OJP Models by default. External models by choice.** OJP Auto is the default
agent/model, verifies the signed OJP Model registry (2026.12.26.2) and routes
only to verified OJP Model-family deployments; external providers require
explicit enablement and consent and are never auto-selected or used as fallback.
1.3.1 fixes the 1.3.0 Windows NSIS installer crash using unified NSIS 1.2.1.
macOS Universal/arm64/Intel packages are Developer ID signed, notarized by Apple
and stapled; Windows x64 NSIS is unsigned (founder-approved); Linux AppImage/deb
are OpenPGP signed and verified. See the v1.3.1 GitHub release assets,
SHA256SUMS.txt, SHA256SUMS-linux.txt(.asc), BUILD-INFO.txt and sbom.cdx.json.

Public distribution repository for OJP Applications Ltd desktop releases.

## Latest release: OJP IDE 1.3.0 (26 December 2026)

OJP IDE 1.3.0 implements the OJP Sovereign AI Ecosystem: **Powered by OJP Model.
OJP Models by default. External models by choice.** OJP Auto is the default
agent/model, verifies the signed OJP Model registry (2026.12.26.1) and routes
only to verified OJP Model-family deployments; external providers require
explicit enablement and consent and are never auto-selected or used as fallback.
macOS Universal/arm64/Intel packages are Developer ID signed, notarized by Apple
and stapled; Windows x64 NSIS is unsigned (founder-approved); Linux AppImage/deb
are OpenPGP signed and verified. See the v1.3.0 GitHub release assets,
SHA256SUMS.txt, SHA256SUMS-linux.txt(.asc), BUILD-INFO.txt and sbom.cdx.json.

# OJP IDE releases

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

![OJP IDE workspace in OJP Midnight](screenshots/01-workspace-dark.png)

![Review-before-apply coding agent](screenshots/03-agent-review.png)

![Full-width integrated terminal](screenshots/05-terminal.png)

## Download OJP IDE 1.2.0

All files are attached to the [v1.2.0 release](https://github.com/obinnajohnphill/ojp-ide-releases/releases/tag/v1.2.0).

| Platform | File | Notes |
| --- | --- | --- |
| macOS Universal | [OJP-IDE-1.2.0-universal.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-universal.dmg) | Recommended · Apple Silicon + Intel |
| macOS Apple Silicon | [OJP-IDE-1.2.0-arm64.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-arm64.dmg) | arm64 |
| macOS Intel | [OJP-IDE-1.2.0-x64.dmg](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-x64.dmg) | x86_64 |
| Windows x64 | [OJP-IDE-1.2.0-x64-portable.exe](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-x64-portable.exe) | Portable; unsigned |
| Linux x64 | [OJP-IDE-1.2.0-x86_64.AppImage](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-x86_64.AppImage) | `chmod +x`, then run |
| Linux x64 (Debian/Ubuntu) | [OJP-IDE-1.2.0-amd64.deb](https://github.com/obinnajohnphill/ojp-ide-releases/releases/download/v1.2.0/OJP-IDE-1.2.0-amd64.deb) | `sudo apt install ./OJP-IDE-1.2.0-amd64.deb` |

macOS ZIP archives are available on the same release. Verify downloads against
`SHA256SUMS.txt` and the signing notes in `BUILD-INFO.txt`.

## Install notes

- **macOS:** open the DMG and drag **OJP IDE** into **Applications**. The macOS
  builds are Developer ID signed, notarized and stapled by Apple.
- **Windows:** run the portable EXE. It is unsigned, so SmartScreen may warn. A
  signed installer requires authorised Windows signing infrastructure.
- **Linux:** run the AppImage after `chmod +x`, or install the `.deb` with `apt`.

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

OJP IDE works with local Ollama models and with external providers using your own
API key: OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek or a custom
OpenAI-compatible endpoint. Third-party inference charges are separate from any
OJP IDE licence. OJP does not embed shared production API keys in the app.

## Support

- Website: <https://ojpapps.com>
- Contact: <https://ojpapps.com/contact.html>
- Email: <hello@ojpapps.com>

© 2026 OJP Applications Ltd. All rights reserved. OJP IDE is proprietary
software. Third-party components retain their own licences; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
