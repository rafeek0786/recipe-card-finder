<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/banner-mobile.svg">
    <img src="docs/banner.svg" alt="Recipe Card Finder — Keep your recipes. Find your next meal. Emerald, orange and cream culinary banner." width="1180">
  </picture>
</p>

<p align="center">
  <img src="docs/badge-python.svg" alt="Python — 3.11 tested" width="230">
  <img src="docs/badge-streamlit.svg" alt="Streamlit — 1.68 tested" width="230">
  <img src="docs/badge-sqlite.svg" alt="SQLite — built-in persistence" width="230">
</p>

# Recipe Card Finder

**A personal recipe collection, searchable by what you want to cook.**

Save ingredients and instructions, browse recipe cards, and find ideas from ingredients already in your kitchen. A small Python application with a Streamlit interface, SQLite recipe storage and a rule-based recipe helper.

**Local educational project · No paid API · No GPU required**

[Overview](#overview) · [Screenshots](#genuine-application-screenshots) · [Setup](#first-time-setup--windows) · [Start](#windows-quick-launch) · [Limitations](#existing-limitations)

> **What the assistant actually does:** the interface calls it “AI Assistant.” It matches your question against saved recipes using keywords, a small synonym/spelling dictionary and fuzzy recipe-name matching. It does **not** use a language model, generate new recipes or calculate nutritional advice.

## Overview

Recipe Card Finder brings recipe names, ingredients, preparation steps and optional media into one local workspace. Registered users can add recipes and manage their own entries; everyone signed in can browse the saved collection. The existing interface displays the shorter heading **Recipe Card**.

### Project purpose

Practice a complete, understandable Python application workflow: form input, local account sessions, persistent CRUD operations, text search and simple ingredient matching. It is a learning project for organizing recipes, not a production service or a food-safety authority.

## Key features

| Feature | Implemented behavior |
| --- | --- |
| Account flow | Local signup, login and logout using Streamlit sessions. See the security limitations below. |
| Recipe cards | Save a name, ingredients and preparation steps; browse the shared collection. |
| Personal collection | Edit or delete your own recipes from **My Recipes**. |
| Text search | Case-insensitive substring matching across names, ingredients and steps. |
| Recipe helper | Suggest up to five matching saved recipes, or retrieve a saved recipe’s ingredients or steps. |
| Media attachments | Optional JPG/PNG image and MP4 video upload controls. These paths were source-inspected, not exercised in the documentation audit. |
| Local persistence | Recipe records in SQLite; media in local folders. No cloud account or external AI service. |

An existing administrator branch can edit/delete all recipes. Its account provisioning and behavior were not tested; this README does not provide administrator credentials or ask you to modify the account store.

## Genuine application screenshots

These are **actual browser captures of the unchanged application**, running with an isolated, newly created demonstration account and explicitly named demo recipes. They are not generated mockups. The original photographic background and UI contrast are preserved. Expand each image to inspect it.

<details>
<summary><strong>01 · Login — original application entry screen</strong></summary>

<img src="docs/screenshots/login.jpg" alt="Original Recipe Card login screen with empty credential fields" width="1180">

</details>

<details open>
<summary><strong>02 · Recipe collection — saved demonstration recipes</strong></summary>

<img src="docs/screenshots/recipes.jpg" alt="Actual recipe gallery displaying Demo - Tomato Rice and Demo - Herbed Pasta" width="1180">

</details>

<details>
<summary><strong>03 · Search — filtering the saved collection</strong></summary>

<img src="docs/screenshots/search.jpg" alt="Actual Streamlit recipe search using demonstration records" width="1180">

</details>

<details>
<summary><strong>04 · Recipe helper — matching stored ingredients</strong></summary>

<img src="docs/screenshots/assistant.jpg" alt="Original AI Assistant interface returning rule-based suggestions from saved demo recipes" width="1180">

</details>

<details>
<summary><strong>05 · Narrow screen — original Streamlit layout</strong></summary>

<img src="docs/screenshots/mobile.jpg" alt="Narrow-screen view of the unchanged Recipe Card application" width="390">

</details>

Capture provenance and checksums: [SCREENSHOTS.json](docs/SCREENSHOTS.json). The culinary banner and architecture diagram are documentation illustrations, not application screenshots.

## Technologies used

| Technology | Actual use |
| --- | --- |
| Python | Application logic; Python 3.11 used for the documentation audit. |
| Streamlit | UI, forms, navigation, upload controls and session state. Version 1.68.0 tested. |
| SQLite / `sqlite3` | Recipe persistence through `db.py`; no separate database server. |
| JSON / `hashlib` | Legacy local account storage and password handling. Not production-grade authentication. |
| `re` / `difflib` | Text normalization, matching and fuzzy recipe-name comparison. |
| HTML / CSS | Existing Streamlit styling and background presentation. |

The root `requirements.txt` includes the required Streamlit dependency and retains the original `gtts` entry. `images/requirements.txt` is a legacy Streamlit declaration; the root file is sufficient for the first-time setup below. The inspected active code does not use `gtts` or provide speech output.

## Application workflow

1. **Sign up and sign in** with a disposable local demonstration account.
2. **Add Recipe:** enter a name, ingredients and steps; optionally attach supported media.
3. **View Recipes:** browse saved cards, or **Search** by a text fragment.
4. **AI Assistant:** ask for ingredient-based suggestions or a named recipe’s saved details.
5. **My Recipes:** update or delete your own entries; SQLite retains the changes.
6. **Logout** when finished; stop the local server with **Ctrl+C**.

## Project architecture

<img src="docs/architecture.svg" alt="Browser connects to Streamlit app.py; app uses local accounts, media, rule-based helper and SQLite persistence" width="1080">

| Component | Responsibility |
| --- | --- |
| `app.py` | Streamlit pages, local authentication/session flow, forms and media handling. |
| `db.py` | SQLite initialization, recipe reads, saves, synchronization and deletion. |
| `ai_bot.py` | Reads saved recipes through `db.py` and returns deterministic matching results. |
| `users.json` | Local account file, relative to the server’s working folder. |
| `recipes.db` | Runtime SQLite recipe database, created in the working folder. |
| `images/`, `videos/` | Runtime attachment folders. |

There is no separate React frontend, API server, trained ML model or LLM integration in this application.

## First-time setup — Windows

Open the existing **recipe-card-finder** project folder in VS Code, then choose **Terminal → New Terminal**. If you need a new checkout, first clone [this repository](https://github.com/rafeek0786/recipe-card-finder).

With Python 3.11 installed, run these commands **once for a new environment**:

```powershell
py -3.11 -m venv "$env:LOCALAPPDATA\RecipeCardFinder\.venv"
& "$env:LOCALAPPDATA\RecipeCardFinder\.venv\Scripts\python.exe" -m pip install -r requirements.txt
```

If you already created this environment and the application is running, do not recreate it. Use the second command only when installing updated requirements. If installation fails, resolve the reported error before launching.

The root requirements now include **Streamlit 1.68.0**, which the original `gtts`-only file omitted. `gtts` is retained from the existing requirements, although the active application does not use it for speech. All other directly imported libraries are Python standard-library modules or the local `db.py` and `ai_bot.py` modules; no separate database server or AI model is required.

## Windows Quick Launch

**Machine-specific commands:** these paths match the existing Windows project location. After opening VS Code’s terminal, run:

```powershell
Set-Location "$env:USERPROFILE\OneDrive\Desktop\projects\recipe-card-finder"
& "$env:LOCALAPPDATA\RecipeCardFinder\.venv\Scripts\python.exe" -m streamlit run app.py --server.port 8606
```

**Browser:** [http://localhost:8606](http://localhost:8606)

Wait for Streamlit’s startup message, then open the browser URL. Press **Ctrl+C** in the same terminal to stop. If the application is already running on port 8606, use that instance instead of starting a duplicate. For explicit loopback-only binding, append `--server.address 127.0.0.1` to the launch command.

The application uses the current project folder for `users.json`, `recipes.db`, `images/` and `videos/`. Launching this checkout resumes its existing local data. Keep account files, databases and uploads out of new commits; do not overwrite or delete them during setup. This legacy educational application is not intended for public hosting.

## Usage instructions

Use **Signup** to create a new, disposable local account. Do not reuse a password from another service. No bundled account or administrator password is needed for the regular-user workflow.

For a small demonstration, save a recipe named `Demo - Tomato Rice` with `rice`, `tomato` and `salt` on separate ingredient lines and your own clearly marked demonstration steps. Then try:

| Page | Example | Result type |
| --- | --- | --- |
| Search | `tomato` | Saved recipes containing that text. |
| AI Assistant | `I have rice and tomato` | Up to five ingredient-matched saved recipe names. |
| AI Assistant | `ingredients for Demo - Tomato Rice` | The stored ingredient text. |
| AI Assistant | `how to cook Demo - Tomato Rice` | The stored preparation steps. |
| My Recipes | Edit or delete the demo entry | Persistent changes to your own recipe. |

Ingredient suggestions use simple text rules. They do not check allergies, dietary suitability, nutritional balance, quantities or cooking safety. Review every recipe yourself.

## Project folder structure

```text
recipe-card-finder/
├── README.md
├── app.py                    # Streamlit UI and local account flow
├── ai_bot.py                 # Rule-based saved-recipe helper
├── db.py                     # SQLite operations
├── requirements.txt          # Streamlit plus retained gtts dependency
├── assets/                   # Original application background images
├── images/
│   ├── requirements.txt      # Existing Streamlit dependency declaration
│   └── videos/recipes.json   # Legacy file; not the active recipe database
├── recipes.json              # Legacy file; active code uses SQLite instead
├── users.json                # Existing local account file; do not publish new data
└── docs/                     # Banner, logos, genuine captures and verification
```

At runtime, `recipes.db`, `images/` and `videos/` are written under the **working folder**. Keep local accounts, databases and attachments out of new Git commits. No existing account or recipe data needs to be copied or reset for setup.

## Existing limitations

- **Legacy authentication:** normal-user passwords use unsalted SHA-256, and the administrator branch compares stored strings directly. This is not suitable for sensitive credentials or public hosting. No security hardening is claimed by this README update.
- **Local-file persistence:** account data is JSON and recipe synchronization can rewrite the recipe table. Concurrent writes, account isolation under adversarial use and production deployment are not verified.
- **Simple matching:** the helper has a small English keyword/synonym vocabulary. It retrieves saved content; it can miss requests and has no conversational memory or generative model.
- **Media and edits:** upload paths exist, but robust content validation, attachment cleanup and rename-collision handling are limited. Uploads and the admin workflow were not browser-tested in this audit.
- **Original UI:** photographic backgrounds can reduce text contrast. Narrow-screen behavior was captured, but a full accessibility audit was not performed. No interface redesign was made.
- **Dependency / release scope:** install from the corrected root requirements. Cross-platform compatibility, production deployment and a full security audit are not verified. CI status is reported separately from local installation checks; no workflow is added by this correction.

## Verification & documentation assets

The unchanged application was run in an isolated working folder. Browser checks passed for signup, login, recipe creation, gallery, search, suggestions, stored-step retrieval, owner editing and deletion. SQLite was queried after the operations to confirm the remaining demonstration record.

Current setup verification: a fresh Python 3.11 virtual environment installed successfully from the corrected root requirements; `pip check`, real application startup, signup/login, recipe CRUD, search and helper browser checks passed with isolated data on a separate test port. The existing running application and records were not altered.

See [the original documentation verification record](docs/VERIFICATION.md), [original audit source snapshot](docs/SOURCE_SNAPSHOT.json), [screenshot inventory](docs/SCREENSHOTS.json) and [asset acknowledgements](docs/ASSET_NOTICES.md). The banner, logo and diagram are original documentation artwork; technology marks come from the credited Devicon collection. Documentation colors do not change the application’s UI.

## Author

**Mohammed Rafeek** · Final-year B.Sc. Artificial Intelligence & Machine Learning student, Nehru Arts and Science College, Coimbatore.

[GitHub · @rafeek0786](https://github.com/rafeek0786) · [Recipe Card Finder repository](https://github.com/rafeek0786/recipe-card-finder)

This project demonstrates a small Python recipe-management workflow. Its implementation should be assessed on the source and verification evidence, not as a claim of production security or advanced AI capabilities.
