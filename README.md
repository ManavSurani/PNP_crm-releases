# PNP CRM — Setup

PNP CRM runs on your own Windows PC. Your data stays on this PC.

## Install (one time)

1. Open the **[latest version](https://github.com/ManavSurani/PNP_crm-releases/releases/latest)** page.
2. Under **Assets**, click the file named **`PNP-CRM-Setup-…exe`** to download it.
   (You do not need the `.sha256` file. The CRM uses it by itself to check updates.)
3. Double-click the downloaded file.
   - If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**.
   - If your browser asks whether to keep the file, choose **Keep**.
4. Click **Install**, then **Finish** (leave **Open PNP CRM** ticked). You don't need admin rights, and the setup asks no other questions.
5. PNP CRM opens. The first time, it shows a short **setup screen**:
   - your name, email address and a password (this is your login);
   - a **recovery phone number** (used if you forget your password);
   - cloud backup is **optional**: choose **Skip** to keep backups on this PC only.

You will find a **PNP CRM** icon on the desktop and in the Start menu.

## Updates (automatic)

Each time you open PNP CRM with the desktop icon while the PC is online, it checks this page for a newer version.
If there is one, it downloads it, checks it, installs it, and opens the new version. You don't have to do anything.

- If there is no internet, the CRM opens as normal and updates the next time.
- An update never deletes your data. Before an update, the CRM makes a copy of your data. If the new version would
  remove or change any data, the update stops and your current version keeps working.

## Good to know

- **Needs:** Windows 10 or 11, and Microsoft Edge or Google Chrome (Edge comes with Windows).
- **Your data:** stored on this PC in `%LOCALAPPDATA%\PNP CRM`. Make backups from **Settings → Backup & Restore**.
- **Uninstall:** Windows Settings → Apps → PNP CRM → Uninstall. Your data folder is kept.
- **Forgot your password?** On the login page, use your email and your recovery phone number.
