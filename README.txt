FAR HORIZON SHIPBOARD COMPUTERS — BUILD 5

FILES
- index.html — main terminal selection homepage
- bridge.html — Bridge computer
- operations.html — Operations computer
- engineering.html — Engineering computer
- shared.css — shared visual style
- config.js — GM-set passwords and Google Sheets CSV URL
- engineering_status_template.csv — example status table
- assets/ — ship emblem and crew portraits

DEPLOYMENT
Upload all files and the assets folder to the same GitHub Pages directory.

PASSWORDS
TEMPORARY REVIEW PASSWORD: every computer and restricted section currently uses: test
Change these values in config.js before sharing the site with players.
All restricted diagnostic headings remain visible after unlocking.
Passwords in static JavaScript are tabletop access gates, not real security.

ENGINEERING STATUS SHEET
Create a Google Sheet with one tab named Engineering Status. Import engineering_status_template.csv, keeping the two columns System and Status.
In Google Sheets, use File > Share > Publish to web. Select the Engineering Status tab and Comma-separated values (.csv), then publish. Copy the published CSV URL into engineeringStatusCsvUrl in config.js.
The published sheet is publicly readable by anyone with the URL, so include only player-visible system names and statuses. Do not put passwords, private GM notes, or secret clues in it. Changes may take a short time to appear after editing.
The sheet needs two columns: System,Status. Use the exact system names in engineering_status_template.csv. Allowed statuses are OFFLINE, DEGRADED, and ONLINE. Any missing or invalid value defaults to OFFLINE. The published CSV URL is already configured in config.js.
Engineering checks the sheet every 30 seconds. The CSV reader supports quoted CSV fields and locates the System and Status columns by header name. Any missing or invalid status defaults to OFFLINE. If the sheet cannot be reached, all systems display OFFLINE.

TESTING NOTE
Opening index.html directly from a file:// location can cause browsers to block the Google Sheets request. Test live status updates from a hosted site (such as GitHub Pages), or run a local web server from this folder. For example, with Python installed, open a terminal in this folder and run: python -m http.server 8000. Then visit http://localhost:8000. A browser's local file restrictions are separate from whether the published CSV is valid.
Only publish player-visible system names and statuses.

OPERATIONS CARGO
Cargo table headings are clickable to sort the manifest. Stowage positions use a simple single-bay grid: letter = row, number = position.
The manifest has a separate Special Tags column. The data slate is urgent and secure/do-not-open; the industrial equipment container is sealed/do-not-open; Tavrenimab has a TEMP CONTROL tag; medical supplies for Varda are URGENT and CRITICAL; the routine pharmaceutical consignment has no special tag. The antibody and pharmaceutical consignment are stowed adjacent to the data slate.

NOTE
All password fields are temporarily set to test for review. The published Google Sheets CSV URL is configured in config.js.

PERSONNEL PHOTOS
Crew portraits in the Operations Personnel Roster can be clicked (or keyboard-activated) to view enlarged images.

Engineering status display: ONLINE (green), DEGRADED (yellow), OFFLINE (red), UNKNOWN (gray). UNKNOWN is displayed when the CSV cannot be reached, a system row is missing, or its status is blank/invalid.
