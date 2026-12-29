# Changes in node-red-contrib-socketcan

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

## v1.5.1 - 2026-12-29

- package.json had the `node-red` section twice, and the second one (only `version`) replaced the list of nodes: node-red loaded none of the nodes of 1.5.0. The two are merged
- Removed the unused `bcrypt` dependency (a second native build on every install)
- README: newer npm versions block install scripts; approve socketcan and rebuild
- Docs: link to the documentation at the top of the README

## v1.5.0 - 2026-12-01

- socketcan updated to ^4.3.2 (was pinned to 4.2.3). It rejects CAN data longer
  than 8 bytes (64 for CAN FD) instead of overflowing the frame buffer, and the
  receive channel now survives the interface going down and up.
- Supported Node.js versions follow socketcan: ^22.22.2, ^24.15.0 or >=26.0.0.
- socketcan-in (send): stop processing a message after a validation error.
  Invalid frames were still sent and `done` was called twice; an unknown data
  format sent an empty frame, and an unrecognised string payload threw a
  TypeError. The real data length is now checked, not only `dlc`.
- Copyright notices now read "Ake Hedman and contributors".
- Excluded local .codacy config from the npm package and git.
- Updated transitive dependencies.
- Bump undici from 6.27.0 to 6.28.0 (7c5b5a3)
- Bump tar from 7.5.16 to 7.5.22 (1f15db8)
- Updated metadata (d9a7707)

## v1.4.2 - 2026-06-28

- Updated version (7246019)
- Upgraded socketcan lib to latest (6126df3)
