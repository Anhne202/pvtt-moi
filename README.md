# PVTT — deployed source snapshot

Exported from the running PVTT deployment (2026-12-26). This is a source-oriented,
sanitized subset of the supplied production backup, not an original development
Git history or a complete restore image.

## Layout
- `pvtk181-r5c175-cap20-qwrite/`: live service implementation, lane entrypoints,
  scripts and worker code.
- `pvtk181/`: shared worker code, SQL migrations, runtime scripts and client code.
- `pvtk181/dist/client/source-uncompressed/`: decoded JavaScript, CSS and HTML
  from the deployed compressed-assets directory (for source inspection).

## Limitations
No Node runtime binary, installed dependencies, database dumps, media, asset
packs, generated data JSON, hidden backup directories or production configuration
are included. Original absolute symlinks are not published.
The snapshot is not independently verified to build or run. Restore any
required private configuration and authorized assets separately.
