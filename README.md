# CareerKhoj — Phase 1

CareerKhoj is a responsive, installable web app for exploring career options and education pathways.

## What's working in Phase 1
- Career search and category filters
- Eight starter career profiles with pathways after Class 10, Class 12 and graduation
- Entrance exams, courses, skills, work settings, challenges and official links
- Save careers and compare two careers
- English and Hindi interface labels
- Local browser storage for saved careers and language preference
- PWA manifest and service worker for install/offline caching

## Run locally
Because the app loads `careers.json`, open it through a local web server rather than opening `index.html` as a file.

### Easiest option
Use VS Code with the Live Server extension and open `index.html`.

### Python option
From this folder run:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a GitHub repository, for example `careerkhoj`.
2. Upload all files and folders from this project to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the exact URL shown in Pages settings.
6. Open that URL in Chrome on Android → menu → Install app / Add to Home screen (wording varies).

## Current limitations — important
- This is a Phase 1 prototype, not a complete global career encyclopedia.
- The included database has eight sample careers. Each profile needs review and expansion before production use.
- The visible interface is currently translated into English and Hindi. Other Indian languages are planned; selecting a language does not yet imply that full translations exist.
- Career records are starter content. Eligibility, duration, exams, fees and licensing rules can change. Verify with the linked official authorities and institutions.
- Saved careers and preferences are stored only in the current browser on the current device. There is no cross-device account sync yet.
- AI assistance is an architecture placeholder in this phase; no AI API is connected. Add a secure backend before integrating an AI provider. Never put a secret API key in browser JavaScript or GitHub Pages.
- Firebase/cloud database, user accounts, admin editing, source review workflow and AI chat are Phase 2/3 work.

## Suggested production architecture
- Web/PWA client: React or keep the current lightweight JavaScript client
- Android packaging: PWA first; later wrap or build native Android if needed
- Backend: Node.js/Express or Python/FastAPI
- Database: Firestore or PostgreSQL
- Content model: Career → pathways by education level → steps → eligibility → exams → courses → costs → sources → reviewedAt
- AI: server-side endpoint with retrieval from reviewed career records; show citations and clearly label generated guidance
- Admin CMS: draft/review/publish workflow with source URLs, reviewer, reviewed date and change history
- Localization: translated UI strings and reviewed career content for each language

## Suggested next phases
- Phase 2: Firebase authentication, cloud bookmarks, admin career editor and more career profiles
- Phase 3: AI career Q&A grounded in the career database, citations and multilingual translation
- Phase 4: expand India coverage and add verified international pathways
