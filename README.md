# RooAGI Desktop components

Releases of this repository carry the manifest that RooAGI Desktop reads to
offer optional components (Settings → Components and the first-launch setup
guide).

- `components.json` is attached to each release. Desktop reads
  `releases/latest/download/components.json`.
- For each component and platform it lists an HTTPS address, the archive's
  SHA-256 and size, and the file to run. Desktop checks the SHA-256 before it
  unpacks anything.
- Most components are not copied here. The manifest points at the upstream
  download (npm or the project's own release) and only records its checksum.
  Archives that RooAGI hosts, such as LibreOffice, are attached to the release.

This repository holds no source code. The manifest is built by RooAGI Desktop's
`npm run components:manifest`, and licences for hosted archives stay with the
projects that publish them.

To use another manifest, put `{ "manifestUrl": "https://…" }` in
`<RooAGI data folder>/components/config.json`.
