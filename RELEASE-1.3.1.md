# OJP IDE 1.3.1 — Windows installer fix and capability registry 2026.12.26.2

OJP IDE 1.3.1 fixes the 1.3.0 Windows NSIS installer crash by rebuilding with the
unified NSIS 1.2.1 toolset and embeds signed registry 2026.12.26.2. Automatic routing and
fallback use only verified OJP Model-family deployments installed on the local
OJP AI Engine; external providers are disabled by default and require explicit
enablement, per-provider consent and allow-external policy.

## Highlights
- OJP Auto default agent/model; signed registry 2026.12.26.2 verification and refresh; capability roles fail safely rather than falling back to text-only models.
- Settings schema v2 migration preserves explicit external choices; external providers never auto-selected or used as fallback.
- First-run setup wizard prepares pinned OJP AI Model 0.8.0 from the bundled Modelfile and verifies inference.
- Editor, terminal, Git, language servers and offline use preserved.
- macOS Developer ID signed/notarized/stapled; Linux AppImage/deb OpenPGP signed; Windows NSIS unsigned founder-approved.
- OJP Vision 0.1.0 is verified on macOS arm64 in OJP AI Platform 1.2.0; OJP IDE has no image-input UI; no OJP-managed hosted inference service is claimed.

## Verification
Native Windows candidate validation: 1.3.1 NSIS installer installed and launched with version 1.3.1 (1.3.0 installer failed with 0xC0000005). 23 Vitest tests, typecheck and production build passed. Release artefacts include
SHA-256 checksums, signed update feeds (latest-mac.yml, latest.yml,
latest-linux.yml), Linux OpenPGP signatures and CycloneDX SBOM.
