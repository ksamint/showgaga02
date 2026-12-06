# Using this public asset repo

- Find a gallery in [README.md](README.md). Read its `index.json` before opening images. Paths are relative to the catalog.
- Use `labels` to shortlist assets, inspect the previews, and keep the recorded SHA-256 when exact file identity matters.
- Publish only previews the gallery owner has selected for public use. Keep originals, private gallery metadata, signed URLs, and credentials outside this repo.
- Update the images and catalog in the same pull request. Check that the catalog and folder contain the same assets and that every byte count, dimension, and SHA-256 matches. Keep GitHub Actions disabled.
