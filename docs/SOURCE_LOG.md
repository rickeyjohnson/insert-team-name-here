# Source Log

**Owner:** Premajyoti Gammon · Every source of images or labeling rules gets a row. Copy license and attribution text exactly as the source states it.

| Source | URL | License | Required attribution | What we used | Images | Accessed | Added by |
|---|---|---|---|---|---|---|---|
| TACO: Trash Annotations in Context | https://github.com/pedropro/TACO | CC BY 4.0 | Proença, P.F. and Simões, P., "TACO: Trash Annotations in Context for Litter Detection", arXiv:2003.06975 (2020) | Annotations (COCO JSON) and cropped bounding boxes mapped to 3 project classes | 815 usable of 1,030 screened crops (from 589 unique photos after cleaning) | 2026-10-04 | John Sampson |
| Team photos | — (taken by team members) | Team-owned, for COMP 365 | COMP 365 Team: Dakarai Lanes, Rickey Johnson, John Sampson, Amaka Okoro, Premajyoti Gammon | Clean, single-item photos across lighting and backgrounds | Target ~125 photos (3 recycling demo photos tested so far) | 2026-10-15 | All members |
| EPA: How Do I Recycle Common Recyclables | https://www.epa.gov/recycle/how-do-i-recycle-common-recyclables | Public Domain (U.S. Federal Government) | U.S. Environmental Protection Agency (EPA) | Three-class categorization rules & guidance statements (no images used) | 0 | 2026-10-01 | John Sampson |

## Notes

- TACO photos maintain original photographer licenses (CC BY 2.0, CC BY-NC 2.0, Flickr licenses); individual image license strings are logged in `data/metadata/images.csv`.
- EXIF metadata is stripped from all processed team photos to protect student privacy and remove location data.
- Add a new row to this table before introducing any external dataset.
