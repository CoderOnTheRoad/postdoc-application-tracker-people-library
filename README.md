# Postdoc Application Tracker

A static tracker for postdoc applications and people. It runs locally or on GitHub Pages. Records stay in browser storage unless you connect a folder that Google Drive for desktop syncs.

## Run locally

Use Chrome or Edge. Start a local server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. The folder picker needs a secure browser context, so use localhost or the HTTPS GitHub Pages address instead of opening the HTML file directly.

## Connect a Google Drive folder

1. Install/sign in to Google Drive for desktop and make sure the folder you want is inside a synced My Drive location.
2. In the tracker, open **Storage settings → Choose folder** and select that specific folder in the browser picker.
3. Grant read/write access. The tracker creates `postdoc-tracker-data.json` in the selected folder and writes application files under `Applications/`.
4. On the GitHub Pages version, choose the same Drive-synced folder again. Browser folder permissions are kept separately for the local and hosted site origins.

The website does not upload records or CVs to GitHub. Google Drive for desktop handles syncing the selected folder. Chrome or Edge is required for folder access. Keep one tracker page active while making edits; simultaneous edits in multiple open copies can overwrite a newer snapshot.

## Save an application from ChatGPT

1. Send ChatGPT the profile, role/lab details, and your CV. Ask for a tailored CV and outreach email.
2. Ask ChatGPT to return an application package using the schema below, plus the tailored CV as a file if you need DOCX/PDF formatting.
3. In the tracker, choose **Save from ChatGPT**, paste the JSON package, and optionally attach the CV and source screenshots/files.
4. The tracker creates the application record, adds the PI/contact to People when a `person` is supplied, and saves the email, CV text, and attachments in that application's Drive folder.

The handoff is a copy/paste step: a static page cannot read this chat directly. The tracker stores the package when you submit it.

```json
{
  "schema": "postdoc-application-package/v1",
  "application": {
    "institution": "Institution name",
    "lab": "Lab or PI",
    "role": "Postdoctoral Fellow",
    "location": "City, country",
    "jobUrl": "https://example.org/role",
    "deadline": "YYYY-MM-DD",
    "status": "To review",
    "priority": "Medium",
    "contact": "Contact name",
    "contactEmail": "contact@example.org",
    "jobDescription": "Role details and research-fit notes",
    "notes": "Other useful details"
  },
  "person": {
    "name": "PI or contact name",
    "title": "Principal Investigator",
    "institution": "Institution name",
    "lab": "Lab name",
    "email": "contact@example.org",
    "website": "https://example.org/lab",
    "linkedin": "https://www.linkedin.com/in/example",
    "researchInterests": "Computational biology, microscopy"
  },
  "emailTemplate": {
    "subject": "Postdoctoral inquiry — ...",
    "body": "Email text..."
  },
  "tailoredCvMarkdown": "Optional plain-text/Markdown CV. Upload a DOCX or PDF file for formatted CVs."
}
```

## Publish on GitHub Pages

The `main` branch deploys through the GitHub Actions workflow in `.github/workflows/pages.yml`. Keep CVs, screenshots, application data, Google credentials, and private documents out of the repository.

## Current features

- Application records, status, priorities, deadlines, outreach dates, follow-ups, and activity history.
- People library with profile links, interests, notes, and linked applications.
- Search, filters, overview counts, and follow-up list.
- JSON backup and restore.
- ChatGPT application-package import, saving metadata and files into the selected Drive-synced folder.
- Existing CV-maker URL setting and copied tailoring brief.
