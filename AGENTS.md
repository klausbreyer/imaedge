# imaedge

Follow [WORKFLOW.md](WORKFLOW.md) in this repository.

## What makes imaedge special?

- **Secret link only, no accounts:** Generic mobile photo collector with zero
  trips, albums, titles, accounts, owners, roles or landing page. Long Base62
  `collection_id` (no hyphens), `noindex`, no public lists or sitemap.
- **Originals untouched:** JPEG, PNG and WebP only (no video in MVP). Store
  originals unchanged with full EXIF under unguessable `image_secret` paths;
  no public bucket listing.
- **Resumable upload and failure policy:** Client hashes SHA-256 in IndexedDB
  before uploading and frees local storage only after finalize or server
  acceptance. Finalize is idempotent (`processing`/`done` never revert to
  `uploading`). Failed ingest keeps the original in storage and shows it in
  the processing area (not gallery) for retry or delete.
- **Sorting:** Sort by `effective_taken_at` (EXIF, fallback upload time) then
  ID; manual reorder updates DB metadata only (convert mixed time zones via
  UTC), never EXIF.

## Ways to hurt yourself

- **Rollback backups:** Never delete the stopped Fly app (`klaus-imaedge-breyer`)
  or Tigris backup buckets without explicit instruction.
- **Single instance:** Mounted `single-instance` volume requires one node in
  `DE`; never add replicas or regions.
