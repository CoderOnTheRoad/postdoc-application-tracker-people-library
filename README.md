# Postdoc Application Tracker

A static, responsive tracker that runs locally in a browser and can be published with GitHub Pages. It currently saves records in that browser's local storage and supports JSON backup/restore.

## Run locally

Open `index.html` in a browser for local-only use. If you later add Google OAuth, use a local web server such as `python3 -m http.server 8000` and open `http://localhost:8000`; Google sign-in does not work from a `file://` URL.

## Publish on GitHub Pages

1. Put `index.html`, `styles.css`, `app.js`, and this README in a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Choose the branch and folder containing `index.html`, then save.

The published page is a public static site. Do not commit CVs, application data, Google tokens, or secrets to the repository. The current local-storage version keeps records in the browser profile where they were entered; use **Export backup** and **Import backup** to move them between browsers.

## Current features

- Application records with status, priority, deadlines, outreach, follow-up, links, job notes, and a dated activity history.
- A people library for PIs, recruiters, collaborators, and other contacts, with profile links, interests, notes, follow-up dates, and linked applications.
- Search, status/priority filters, overview counts, and a follow-up list.
- JSON backup and restore for application and people records.
- A ChatGPT tailoring brief for an application, copied from its detail panel.
- Optional CV maker URL in Workspace settings. The button copies the tailoring brief and opens the configured app.

## Google Drive and CV maker integration

Google Sheets/Drive sync and direct CV maker integration are not enabled in this starter version. To add them, provide the Google OAuth web client ID and spreadsheet/folder IDs, and the existing CV maker's URL plus its accepted input/output interface (for example, a deep-link format or API). The web app should then request Google access after sign-in and store only Drive file links/IDs in application records. Keep secrets and private application documents out of GitHub.
