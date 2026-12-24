# ui-palette-meta

Lightweight static JSON presets for dark/light theme color palettes, spacing tokens, and typography fallback metadata.

## Structure

- `palette.json` — Signed static metadata snapshot consumed via CDN.
- `LICENSE` — MIT License.

## Notes

All payloads are integrity-signed with ECDSA P-256 (`SHA256withECDSA`) to protect against intermediate CDN cache corruption.
