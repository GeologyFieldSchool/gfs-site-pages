# Geology Field School: site pages

The code for each page of geologyfieldschool.com, one folder per page. Each folder keeps the newest version and up to 3 before it; older versions live only in the local Archive folder.

Everything here is already public on the live site. Participant pages (they hold phone numbers) and the paid Atlas never go here.

Pastes into Squarespace load files from this repo by commit, through `raw.githubusercontent.com`. See `claude/ATLAS-PUBLISH-PROCEDURE.md` in the Claude project.

## What's live

| Page | Newest here | Live on the site |
|---|---|---|
| Courses / Ainsa | v54 | v54 |
| Courses / Inyan Kara | v65 | v65 |
| Courses / Kanab Utah | v32 | v32 |
| Courses / Kilkee Ireland | v52 | v52 |
| Courses / Rock Springs | v42 | v42 |
| Courses / San Diego | v20 | v20 |
| Courses / Scotland | v55 | v55 |
| Courses / West Texas | v55 | v55 |
| Outcrops / Ainsa Quarry | v10 | v10 |
| Pages / Atlas | loader L3 + app v142 | loader L3 + app v142 (via gfs-atlas-site) |
| Pages / Courses | v10 | v10 |
| Pages / E-Rocks | v12 | v12 |
| Pages / Geo-Hikes | v12 | v12 |
| Pages / Home | v12 | v12 |
| Pages / Participant registration | v1.5 | v1.5 |
| Pages / Payment and cancellation | v11 | v11 |
| Pages / Registered | v6 | v6 |
| Pages / Shop | v10 | v10 |
| Pages / Why us | v27 | v27 |
| Pages / Why us hero | v3 | not live |
| Pages / Artist GeoMagpie | v4 | not live (no /geomagpie page in Squarespace; checked 2026-12-06) |
| Pages / GSA field trip FT27RM406 | v3 | v3 |
| Pages / Home title | v9 | v9 |
| Site-wide / Footer logos | v6 | v6 |
| Site-wide / Header CSS | v5.10 | v5.10 |
| Site-wide / Dark mode | v1.5 | v1.5 |
| Site-wide / Header script | v5.10 | v5.10 |

## Atlas (since 2026-12-05)

/atlas holds only the loader (`Pages/Atlas/Page - Atlas loader vNN.html`: a short script and the plain outcrop list for search engines). The atlas code and base data live in `Pages/Atlas/app/` and are served by the gfs-atlas-site Worker (Atlas chat), which reads them by commit. Which version is live is set in its R2 bucket gfs-atlas-site (`atlas/manifest.json`), not by pasting. Edit-mode changes go live with the Publish button. See `claude/ATLAS-PUBLISH-PROCEDURE.md`.

## Adding a version

1. Run the security checks on the file:
   - no Pix4D master token;
   - no edit links;
   - no pin-edit key;
   - no phone numbers;
   - no email other than the public contact address.
2. Put the file in its page folder, keeping the local file name (`Page - Atlas v71.html`).
3. If the folder now holds more than 4 versions, delete the oldest.
4. Update the table above when a version goes live.
