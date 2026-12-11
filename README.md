# ProjectTrack — Final presentation edition
Academic frontend prototype by Sarvesh Rajendra Bhosale. Sample data only; not an official Petrofac application.

## Run
Open the folder in VS Code and launch index.html using Live Server, or run `python -m http.server 8000` in this folder and visit http://localhost:8000. Demo credentials: admin / 1234. No dependencies.

## New features
Modern interface, live task status donut, global record search, Kanban board with status dropdowns, upcoming deadline alerts, sample-data reset. Existing CRUD, Excel/CSV exports, JSON backup and dark mode retained.

## GitHub Pages
Create a public repository named projecttrack, upload the CONTENTS of this folder (index.html at root), commit to main, Settings > Pages > Deploy from a branch > main > / (root) > Save. Wait for the published URL. No custom domain needed.

## Viva
HTML = structure; CSS = appearance; JavaScript = events, filtering and calculations; LocalStorage = persistent browser data; SessionStorage = demo login state. Kanban updates the status field in the same task array. Chart counts tasks by status and draws a CSS conic-gradient. Search uses case-insensitive name matching. Deadline alerts compare ISO date strings. Reset requires confirmation and replaces local records. Login is not secure authentication. No backend or real employee data.
