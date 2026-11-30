# Catalogue releases

## catalogue-1

Published on 28 November 2026. Sequence 1, schema 1. See the [release page](https://github.com/saiko-app/catalogue/releases/tag/catalogue-1) for the catalogue version, assets and notices.

| Files | Contents |
| --- | --- |
| `manifest.json`, `catalogue.sqlite` | Unsigned Saiko 3 update metadata and the primary database, derived from structured PsychonautWiki data under CC BY 4.0. |
| `tripsit-data.json`, `tripsit-claims.sqlite`, `tripsit-notice.txt` | Separate TripSit datasets and their non-commercial terms. |
| `release.json`, `sources.json`, `ATTRIBUTION.md` | Release provenance, file hashes, source inventory and attribution. |

The primary database contains 5,316 claims, including 1,798 dose claims, 1,625 duration claims and 1,893 notes. Of these, 132 are marked withdrawn. These totals correct the outdated dose and withdrawal counts in the attached `ATTRIBUTION.md`. The published assets are unchanged.

New releases use new sequences. See the [update format](../spec/update-v1.md) for how Saiko verifies the primary database and its manifest.
