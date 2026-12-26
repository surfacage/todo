# Synthwave to-do

A simple to-do list in a single file, `index.html`. Tasks are saved to `Code/todo/Todo.xlsx` in OneDrive. Without signing in, they stay in the browser.

## Setup

1. Host `index.html` on an https address, for example GitHub Pages (Settings > Pages > Deploy from a branch > `main`, `/ (root)`).
2. In the Azure portal, open the app registration and add the app's exact address, including the final slash (`https://surfacage.github.io/todo/`), under Authentication as a **Single-page application** redirect.
3. Make sure the registration accepts personal Microsoft accounts, which is the only kind the app signs in.
4. Sign in and allow access to your files.

## The workbook

Tasks are on a sheet called `Tasks`. You can edit it in Excel: change a task or its status, add rows, or add your own columns. The app picks the changes up the next time it syncs. Each save rewrites the file, so extra sheets, formulas and formatting are not kept.

## Settings

The application ID, OneDrive folder and file name are set near the top of the app's main script (`CLIENT_ID`, `FOLDER`, `FILE`). The application ID is a public identifier, not a secret. To lock sign-in to one person, set `OWNER` to the account code shown under **Account** in the app.

Includes [JSZip](https://stuk.github.io/jszip/).
