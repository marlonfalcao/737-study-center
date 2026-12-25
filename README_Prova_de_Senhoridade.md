# Prova de Senhoridade

A browser-based study app designed to help pilots prepare for airline seniority and technical knowledge assessments, with a focus on the Boeing 737 NG.

## Overview

**Prova de Senhoridade** brings two independent question banks together in one study interface:

1. **Flight Safety Boeing Questions** — 183 questions covering Boeing 737 NG systems and procedures.
2. **Smart Cockpit Questionnaires** — 751 questions from the Smart Cockpit question bank.

The two banks remain separate. Selecting or studying one bank does not mix its questions with the other bank.

## Features

- Study either question bank independently.
- Practice questions in mixed order or by system/category, where available.
- Review all questions in a bank.
- Receive immediate feedback after answering.
- Track study progress, including correct and incorrect answers.
- Review questions answered incorrectly.
- Reset the study history for the selected question bank, with confirmation.
- Install the app on a supported mobile device's home screen using the browser's **Add to Home Screen** feature.

## Flight Safety Question Bank

The Flight Safety bank contains 183 active questions across these subject areas:

| Subject | Questions |
|---|---:|
| Airplane General, Emergency Equipment, Doors, Windows | 19 |
| Air Systems | 26 |
| Anti-Ice, Rain | 14 |
| Automatic Flight | 18 |
| Communications | 5 |
| Electrical | 27 |
| Engines, APU | 24 |
| Fire Protection | 10 |
| Flight Controls | 40 |
| **Total** | **183** |

Question numbering follows the source material. Question 66 is excluded because it duplicates Question 75. Questions 123–128 are not included because they are absent from the source PDF.

## Progress and Data Storage

Study history is stored locally in the browser using `localStorage`.

- Progress is stored on the device and browser where the app is used.
- The app does not require a user account or a remote database.
- Clearing browser/site data, using a different browser, or switching devices may make locally stored progress unavailable.
- Resetting a bank clears the saved study history for that bank only. It does not delete the question bank.

## Installation on a Mobile Device

The app can be used in a mobile browser and added to the device's home screen.

### iPhone / iPad

1. Open the published app URL in **Safari**.
2. Tap **Share**.
3. Select **Add to Home Screen**.
4. Confirm the app name.

The app uses its web app manifest and icon files to provide its home-screen name and appearance. If the name or icon was recently changed, remove the old home-screen shortcut and add it again after the website has been updated.

## Deployment with GitHub Pages

This is a static web app. GitHub Pages serves the files directly; no server, database, or build process is required.

The repository should keep the following files and folders in the published root:

```text
/
├── index.html
├── manifest.webmanifest
└── icons/
    └── ... app icon image files ...
```

To publish an update:

1. Extract the latest project ZIP.
2. Upload or replace **all** files and folders from the ZIP in the repository root, preserving the directory structure.
3. Commit the changes to the branch and folder configured for GitHub Pages.
4. Wait for GitHub Pages to deploy the update.
5. Reload the site. If an older version still appears, perform a hard refresh or clear the site's cached data.

**Important:** The question banks and app logic are embedded in `index.html` in this version. Therefore, updating `index.html` also updates the questions and application code. The manifest and icon assets are separate files and must also be uploaded to keep the correct home-screen name and icon.

## Disclaimer

This app is an independent study aid. It is not an official Boeing, Flight Safety, Smart Cockpit, or airline publication, and it is not a substitute for approved manuals, operational documentation, company procedures, instructor guidance, or formal training.

Always use the current, approved documentation and your organization's procedures as the authority for operational decisions. Verify study answers against the applicable source material before relying on them.

---

**App name:** Prova de Senhoridade  
**Platform:** Static web application  
**Hosting:** GitHub Pages  
**Progress storage:** Browser local storage (`localStorage`)
