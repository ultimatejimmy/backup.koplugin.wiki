# Privacy Policy

**Effective Date:** October 2, 2026  
**Application:** KOReader Device Backup & Restore Plugin (`backup.koplugin`)  
**Project Repository:** [https://github.com/ultimatejimmy/backup.koplugin](https://github.com/ultimatejimmy/backup.koplugin)

---

## 1. Overview

**KOReader Backup** is a free, open-source plugin designed for the [KOReader](https://koreader.rocks/) document viewer. Its sole purpose is to allow users to create, restore, manage, and synchronize backups of their KOReader settings, reading history, reading statistics, custom fonts, icons, patches, and plugins across their devices.

We strongly value your privacy. This Privacy Policy details how the plugin handles your data and interacts with third-party cloud services like Google Drive.

---

## 2. Information We Do NOT Collect

* **No Analytics or Telemetry:** KOReader Backup does not collect, record, track, or analyze any telemetry, usage analytics, device identifiers, or personally identifiable information (PII).
* **No Central User Accounts:** There are no developer-hosted accounts, user registrations, or central tracking databases.
* **No Developer Access to Files:** The developer has no access to your backups, e-books, reading history, or files stored in your cloud storage.

---

## 3. Google Drive Integration & Data Access

When you choose to connect Google Drive to KOReader Backup, the plugin requests permission for the following Google OAuth scope:

* **Scope:** `https://www.googleapis.com/auth/drive.file`  
  *(See, edit, create, and delete only the specific Google Drive files you use with this app)*

### What Data We Access:
* **Application-Created Files Only:** Under the `drive.file` scope, the plugin has access **strictly and exclusively** to files and folders that the plugin itself creates (such as the `koreader_backups` folder and backup archives created by KOReader).
* **Zero Access to Other Drive Files:** The plugin **cannot** read, scan, view, modify, list, or delete any of your other personal files, documents, photos, or folders stored in your Google Drive.

### How Google Drive Data Is Used:
* **Uploading Backups:** To upload KOReader configuration and library state backup archives (`.zip` or `.tar.gz`) from your local device to your personal Google Drive.
* **Restoring Backups:** To download your previously created backup archives when you choose to restore your configuration on the same or another device.
* **Retention Management:** To list existing backup archives in your designated backup folder so you can inspect them or prune older backups according to your configured retention settings.
* **Deleting Backups:** To remove specific backup archives when you choose to delete them from within the plugin's management menu.

---

## 4. Storage & Security of Credentials

* **Local Token Storage:** OAuth authorization tokens (`access_token` and `refresh_token`) provided by Google are stored locally on your device in KOReader's private configuration directory (`settings/backup_cloud_tokens.lua`).
* **Direct Communication:** Communication with the Google Drive API happens directly between your device and Google's official endpoints (`https://oauth2.googleapis.com` and `https://www.googleapis.com`) using encrypted HTTPS/TLS.
* **No Third-Party Transmission:** Your OAuth credentials, access tokens, and backup files are never transmitted to, inspected by, or stored on any intermediate developer servers.

---

## 5. Data Sharing and Transfer

* **Zero Third-Party Sharing:** We do not sell, rent, trade, lease, or transfer your data or Google account information to any third parties, data brokers, or advertising platforms.
* **Sole Destination:** Your backup archives are stored exclusively in your own personal Google Drive account under your direct ownership and control.

---

## 6. Google API Services User Data Policy Compliance

KOReader Backup's use and transfer of information received from Google APIs to any other app will adhere to the **[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)**, including the **Limited Use** requirements.

---

## 7. User Control & Data Retention

* **Deleting Your Backups:** You can delete individual backups or entire backup archives at any time directly through the KOReader Backup menu or by accessing your Google Drive account via [drive.google.com](https://drive.google.com).
* **Disconnecting / Revoking Access:** You can disconnect Google Drive at any time from within KOReader's Cloud Storage settings.
* **Revoking Google Permissions:** You can immediately revoke KOReader Backup's access to your Google account at any time by visiting **[Google Account Security - Third-party apps with account access](https://myaccount.google.com/permissions)**.

---

## 8. Open Source Code Transparency

The full source code of the KOReader Backup plugin is openly available for audit and inspection:  
[https://github.com/ultimatejimmy/backup.koplugin](https://github.com/ultimatejimmy/backup.koplugin)

---

## 9. Contact

If you have questions, feedback, or concerns regarding this Privacy Policy or the plugin's data handling practices, please open an issue on GitHub:  
[https://github.com/ultimatejimmy/backup.koplugin/issues](https://github.com/ultimatejimmy/backup.koplugin/issues)
