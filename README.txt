GP FITNESS 3.1 – IMAGE MAPPING CORRECTION

This package corrects exercise and alternative image assignments.
- Exercise alternatives now use movement-specific images where a verified matching visual is available.
- Incorrect generic fallbacks have been removed. If an exact image is not available, the app displays a clearly labelled 'Zdjęcie w przygotowaniu' placeholder instead of an unrelated exercise photo.
- Added 16 individual exercise image assets for rear delts, face pull, lateral raises, supported rows, cable rows, pull-through, hip thrust, leg extension, glute kickback and shoulder press variations.
- Service worker cache name updated to gp-fitness-3.1-corrected and new assets are precached.
- Training plans, sets, repetitions, logging and replacement behavior have not been intentionally changed.

DEPLOYMENT
1. Export a backup from the app before replacing files.
2. Extract this ZIP.
3. Upload the CONTENTS of the GP_Fitness_3_1 folder to the repository root, replacing existing files and keeping the assets/exercises folder structure.
4. Commit the changes.
5. Open the live app and perform a hard refresh. If the old version remains, close the app and reopen after the service worker updates.

Note: some alternatives intentionally show a placeholder because the package does not contain a reliable matching photo for that exact exercise. This is preferable to showing a misleading photo.
