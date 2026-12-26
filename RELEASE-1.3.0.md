# OJP IDE 1.3.0 — OJP Sovereign AI Ecosystem

OJP IDE 1.3.0 delivers the OJP Sovereign AI Ecosystem with OJP Auto as the
default agent and signed OJP Model Registry verification. Automatic routing and
fallback use only verified OJP Model-family deployments installed on the local
OJP AI Engine; external providers are disabled by default and require explicit
enablement, per-provider consent and allow-external policy.

## Highlights
- OJP Auto default agent/model; signed registry 2026.12.26.1 verification and refresh.
- Settings schema v2 migration preserves explicit external choices; external providers never auto-selected or used as fallback.
- First-run setup wizard prepares pinned OJP AI Model 0.8.0 from the bundled Modelfile and verifies inference.
- Editor, terminal, Git, language servers and offline use preserved.
- macOS Developer ID signed/notarized/stapled; Linux AppImage/deb OpenPGP signed; Windows NSIS unsigned founder-approved.
- No verified OJP vision model, dedicated reranker weights or hosted OJP inference service is claimed.

## Verification
23 Vitest tests, typecheck and production build passed. Release artefacts include
SHA-256 checksums, signed update feeds (latest-mac.yml, latest.yml,
latest-linux.yml), Linux OpenPGP signatures and CycloneDX SBOM.
