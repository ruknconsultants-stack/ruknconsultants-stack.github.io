# Rukn Accounts: app for phones

The home page of the Rukn Engineering Consultants staff app. Opened in Chrome on a phone, it offers **Install**. The Rukn icon then opens the accounts app full screen.

- `index.html`: the Rukn opening screen and the full-screen frame that holds the accounts app (Google Apps Script, opened with `?app=1`).
- `manifest.webmanifest`: the app's name, colours and icons, so phones can install it.
- `sw.js`: keeps these few files on the phone, so the app opens without internet and says so. Entries are never stored here; they always go to the Google Sheet.
- `icon*.png`, `apple-touch-icon.png`, `favicon-32.png`: the icons, drawn from `icon.svg` and `icon-maskable.svg`.

The accounts, logins and data all stay in the company's Google Sheet. This page holds no data and no passwords.
