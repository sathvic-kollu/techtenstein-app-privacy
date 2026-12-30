# Privacy Policy

**Effective date:** 30 December 2026  
**Last updated:** 30 December 2026

This Privacy Policy describes how **TECHTENSTEIN** (Techtenstein), the brand of **TechTenStein Services Private Limited** ("we", "us", "our"), the developer, publisher and data controller of **DocScan**, handles information when you use the mobile application DocScan (package com.pdfscanner.documents, the "App"), on Google Play and Samsung Galaxy Store. The Google Play version of the App is also the version distributed through other Android app stores (such as those of vivo, OPPO and Xiaomi).

The App scans documents with your camera or from pictures you pick, crops and enhances them, recognises their text (OCR) on your device, and turns them into images, text files or PDF files that you can share. This policy explains what the App stores, which Android access it uses and why, and what third-party services receive.

## 1. Information We Collect

### 1.1 Your Scans and Settings Stay on Your Device

The App does **not** have accounts or sign-in. We run no server for the App. The App does not use Firebase, and it contains no analytics or crash-reporting service of its own. We do not receive your scans, their text, your PDF files or your settings. The advertising software in the App includes analytics components run by the ad partners themselves: Yandex AppMetrica (in Yandex Mobile Ads, both versions) and MyTracker (in VK Ads / myTarget, Google Play version only). See section 1.3.

The App saves the following in its own storage on your device:

- **Your scans:** the finished scan images, and the photos you took with the App's camera to make them.

- **Files made from your scans:** the PDF files (including password-protected PDFs) and text files the App creates when you share a scan or start a WebDAV backup.

- **OCR language files:** the bundled English file and any other language you download (section 2.3).

- **Settings:** your OCR language, whether App Lock is on, notification and review-prompt timing, and similar app settings.

- **WebDAV backup details,** if you enter them: the server address, user name and password (section 3).

- **Install source** (Google Play version only, section 2.5).

- **Ad-free time you earned** with the optional rewarded ad (section 7), and a count of how often you opened the App, used to decide when an app-open ad may be shown.

- **Remove Ads status:** a local record of the store's answer (section 5). Google's consent tool also stores your ad consent choices on your device (section 7).

None of this is added to ad requests. The App turns off Android cloud backup and device-to-device transfer for all of its data, so your scans, settings and WebDAV details are not copied to your Google account or to a new phone. Versions before 2.2.2 allowed Android backup, so a backup made by an older version may still be in your Google account; you can delete it there.

### 1.2 Scans and Recognised Text

Scanning, cropping, filters and text recognition run **on your device**. The App never uploads your scans or their text to us or to the ad partners. Your scans leave your device only when you share them yourself (section 4) or start a backup to your own WebDAV server (section 3).

### 1.3 Information Collected Automatically by Google AdMob and Its Mediation Partners

The free version of the App shows ads from Google AdMob, which may fill them through the mediation partners listed in section 6 (eight in the Google Play version, seven in the Samsung Galaxy Store version). When an ad is requested or shown, the advertising software of Google and of these partners in the App may collect the following, for advertising, ad measurement (analytics), fraud prevention and its own operation:

- **Device identifiers:** your device's resettable Advertising ID and Google's app set ID.

- **Device information:** device model, operating system version, language and similar technical details.

- **IP address and approximate location:** a city- or region-level location may be derived from your IP address. The App has no location permission and never passes location to any ad network.

- **Ad interactions and diagnostics:** ad impressions and clicks, and the advertising software's own crash logs and performance data. In the Google Play version, VK Ads / myTarget, through the MyTracker component built into its SDK, also uses diagnostics and app performance data (such as your Android version, screen type and device information) for analytics and fraud prevention; the App asks MyTracker to turn off its automatic purchase tracking and its location tracking. In both versions, Yandex Mobile Ads includes Yandex AppMetrica, Yandex's analytics component, which likewise uses diagnostics, crash and app performance data (such as your Android version and device information) for Yandex's analytics and fraud prevention.

- **Install referrer:** ad partners such as Yandex and, in the Google Play version, VK Ads / myTarget may be able to read Google Play's install referrer (which link or campaign led to the installation).

- **Unity Ads:** according to Unity, its SDK also collects and shares purchase history (for advertising and analytics), app usage times (for advertising, analytics and fraud prevention) and personal identifiers (for app functionality).

The App contains no advertising software other than Google AdMob and the mediation partners in section 6. The ad partners never receive your scans, their text or your files. Your consent answer (section 7) decides whether ads are personalised; it does not stop Google and the partner that serves an ad from receiving the technical data above when an ad is requested. Buying Remove Ads stops all ad requests.

### 1.4 Email

If you use **Contact us** in the App, your own email app opens a message to us that already contains the App version, your Android version, and your device's manufacturer and model. You can change it before you send it. If you write to us, we receive your email address and what you send, and use them only to answer you.

## 2. Camera, Pictures, Text Recognition and Other Features

### 2.1 Camera

The App asks for camera permission to scan documents with its built-in camera. Photos are taken only when you press the shutter; in ID-card mode the App takes two photos (front and back) and combines them into one scan. The photos are saved in the App's own folder on your device (section 4).

### 2.2 Pictures From Your Gallery

When you import a picture, Android's own picker opens and the App receives only the picture you choose. The App has **no storage permission** and does not scan or upload your files or photos.

### 2.3 Text Recognition (OCR)

Text recognition uses the Tesseract engine **on your device**. English is included in the App and works offline. If you choose another OCR language, the App downloads that language's public data file from GitHub (github.com) once and keeps it on your device; GitHub receives your IP address and basic request data, as with any web request. No scan, text or personal data is sent with the download.

### 2.4 App Lock (Optional)

App Lock is off until you turn it on in Settings. DocScan then asks for your fingerprint, face or screen lock (PIN, pattern or password) when it starts. Android performs the check; the App receives only the result, never your fingerprint, face data or PIN.

### 2.5 Install Source (Google Play Version Only)

The Google Play version reads Google Play's install referrer, which tells which link or campaign led to the installation. It tries on app start until it succeeds, for at most 90 days after the first start, and again after you use **Clear My Data**. The App keeps only the source, medium and campaign name in its private storage and does not send them to us or anyone else. The Galaxy Store version does not read it.

### 2.6 Reminders

The App may show a reminder created on your device after you have not used it for 3 days, at most 5 times a week. On Android 13 and later it first asks for notification permission, never on the first day of use, and shows reminders only if you allow them. There is no notification server and nothing is sent for reminders. You can turn notifications off in your device settings.

### 2.7 Reviews (Google Play Version Only)

After a completed scan, the Google Play version may show Google Play's own review window, at most once every 30 days. A review you write there goes to Google Play, not to us.

## 3. WebDAV Cloud Backup (Optional)

The App has no cloud service of its own. **Cloud backup (WebDAV)** is optional and runs only when you start it in Settings. The App then combines your scans into one PDF and uploads it to the server address you entered, signed in with the user name and password you entered. Only secure (HTTPS) server addresses are accepted. You choose and control that server; we do not receive the backup or your password.

The App saves the address, user name and password so you do not have to type them again. The password is encrypted with a key held in Android Keystore; the address and user name are not encrypted. **Clear My Data** deletes all three and the key.

## 4. Saving and Sharing Files

Your scans, the camera photos they were made from, and the PDF and text files the App makes are stored only in the App's own folders on your device. They are not saved to your shared gallery or Downloads folder.

When you share a scan, its text, a PDF (including a searchable PDF with a hidden text layer, or one combining all your scans) or a text file, Android's share menu opens and the file or text goes only to the app you choose. If you copy text, it goes to your device's clipboard. If you protect a PDF with a password, the App uses that password only to encrypt the file and does not save it; the unencrypted copy made on the way is deleted.

## 5. Purchases

The App offers a single optional one-time purchase, "Remove Ads". It removes all ads; every feature works without it. On Google Play it is processed by Google Play Billing; on Samsung Galaxy Store it is processed by Samsung In-App Purchase, under Samsung's privacy policy. We never see or store your payment details.

The App checks your purchase on your device only, with the store's own software; there is no purchase server of ours. It stores only a local yes/no record that Remove Ads is active, not your order number or payment details. The App asks the store again when it starts, when you return to it, and when you tap **Restore Purchases** in Settings. If the store answers that you no longer own the item, for example after a refund, ads return.

## 6. Third-Party Services

Each service below processes data under its own privacy policy.

- **Google AdMob** (Google LLC) serves the ads in the free version (section 7). [Google Privacy Policy](https://policies.google.com/privacy) · [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites)

- **Google User Messaging Platform (UMP)** (Google LLC) checks whether consent is needed in your region, shows the consent form and stores your choice. [Google Privacy Policy](https://policies.google.com/privacy)

- **AdMob mediation partners**, which may fill ads requested through AdMob and receive the data described in section 1.3:

- **Meta Audience Network** (Meta Platforms) — [privacy policy](https://www.facebook.com/privacy/policy/)

- **InMobi** — [privacy policy](https://www.inmobi.com/privacy-policy)

- **Liftoff Monetize (Vungle)** — [privacy policy](https://liftoff.io/privacy-policy/)

- **Pangle** (ByteDance), including the TikTok Business SDK that Pangle bundles — [privacy policy](https://www.pangleglobal.com/privacy/enduser-en)

- **Unity Ads** (Unity Technologies) — [privacy policy](https://unity.com/legal/privacy-policy)

- **Yandex Mobile Ads** (Yandex), including its Yandex AppMetrica analytics component (both versions) — [privacy policy](https://yandex.com/legal/confidential/en/)

- **BIGO Ads** (operated by Empathy Technology Pte. Ltd. (BIGO Ads)) — [privacy policy](https://www.bigoads.com/privacy)

- **VK Ads / myTarget** (operated by VK; Google Play version only), including its MyTracker component — [privacy policy](https://legal.vk.com/documents/privacy_policy_mytarget)

- **Google Play Billing** (Google LLC, Google Play version) processes the Remove Ads purchase. [Google Privacy Policy](https://policies.google.com/privacy)

- **Samsung In-App Purchase** (Samsung Electronics, Galaxy Store version) processes the Remove Ads purchase. [Samsung Privacy Policy](https://www.samsung.com/global/privacy/)

- **Google Play services** (Google LLC, Google Play version): in-app updates, the in-app review window (section 2.7) and the install referrer (section 2.5). [Google Privacy Policy](https://policies.google.com/privacy)

- **GitHub** (GitHub, Inc.): extra OCR language files are downloaded from github.com (section 2.3). To find out whether an update is required, the Samsung Galaxy Store version also downloads a small version file from GitHub Pages (sathvic-kollu.github.io) each time it starts and when you return to its main screen. GitHub receives your IP address and basic request data, as with any web request; no other data is sent. [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

- **Your WebDAV server** (optional, section 3) is chosen and run by you or your provider, not by us.

## 7. Advertising and Your Consent

The free version of the App is supported by advertising. The App may show banner, native, interstitial, app-open, rewarded and rewarded interstitial ads.

- A banner ad at the bottom of the main screen, the crop screen and the edit (filter) screen.

- One native ad, marked as an ad, in the scanned-pages collection sheet.

- An interstitial (full-screen) ad may appear when you return to the main screen after completing a scan.

- An app-open (full-screen) ad may appear when you come back to the App's main screen: never when the App starts fresh, and not when you come back from another app you opened from DocScan (for example sharing, the gallery, email or the store).

- An optional rewarded ad in Settings: only if you tap the offer, you can watch a short video for a reward described in the App before you watch. It is never shown automatically.

- A rewarded interstitial (full-screen) ad may be offered: the reward is described in the App first, and you can skip the ad.

No full-screen ad is shown while an update check is pending or the "Update required" screen is open.

Each time the App's main screen opens, it asks Google's User Messaging Platform whether consent is required in your region. Where it is (for example in the European Economic Area, the United Kingdom and Switzerland), you are shown a consent form. Ads are requested only when the consent tool says your choices allow it. If you already made a choice on an earlier launch, Google's advertising software may start on that basis while the App checks it again. Your answers reach the ad partners through the consent signals that the form stores and AdMob passes on.

If you refuse consent to personalised advertising, ads are either non-personalised (limited) or not shown at all, depending on your choices.

Where your region requires it, you can change your choices at any time with **Privacy options** in Settings. This item appears only where consent applies to you. When you close the form, the App applies your new choice at once and removes loaded ads if ads are no longer allowed. You can also reset or delete your Advertising ID in your device settings.

The consent tool also records US state privacy choices. When such a choice is stored, the App passes it to Pangle, Unity Ads, Liftoff Monetize and Meta Audience Network (an opt-out reaches Meta as Limited Data Use). If no US choice is stored, the App sends these four nothing; if a stored choice cannot be read, it tells them you opted out.

BIGO Ads and, in the Google Play version, VK Ads / myTarget receive your US state privacy choice as a yes/no flag each time the App checks your consent at launch, before Google's advertising software starts, and again after you change your choices. It is "no" when you have opted out of the sale or sharing of your personal information under US state privacy laws, when your choice cannot be read, or until this launch's consent check has finished successfully.

Yandex Mobile Ads receives a single yes/no consent flag at the same times. It is "yes" only when the consent check allows ads, you have not opted out under US state privacy laws, and either the GDPR does not apply to you or you consented to storing information on your device, building an ads profile and personalised ads (TCF purposes 1, 3 and 4). In every other case it is "no". The App also tells Yandex that you are not to be treated as a child user, because the App is not directed at children.

If Remove Ads is active, the App makes no advertising requests and shows no ads. The consent check still runs when the App opens, and Google's advertising software may still start, but no ad is requested. If you buy or restore Remove Ads while the App is open, loaded ads are removed. While a reward you earned lasts, some or all ads may be hidden, as described in the App.

## 8. Permissions the App Requests

- **Camera:** to scan documents (section 2.1).

- **Notifications** (asked on Android 13 and later, optional): for the reminders in section 2.6.

- **Internet and network state:** for ads, the consent form, purchases, update checks, OCR language downloads and your WebDAV backup. Scanning and English text recognition work without an internet connection.

- **Fingerprint, face or screen lock:** used through Android only if you turn on App Lock (section 2.4).

- **Advertising ID** and **Android ad attribution and topics (Privacy Sandbox):** added by the Google Mobile Ads software and used as described in sections 1.3 and 7. They follow your consent and your device's settings.

- **Install referrer** (Google Play version): section 2.5.

- **Store billing:** used for the Remove Ads purchase (section 5).

The App has **no** storage, location, phone, contacts, calendar, SMS, microphone or account permission. Location and phone-state permissions that ad software could bring are removed from the App.

## 9. Children

The App is not directed to children under 13, and we do not knowingly collect personal information from children. If you believe a child has sent us personal information, contact us and we will delete it.

## 10. Your Rights and Choices

### 10.1 Deleting Your Data

- **One scan:** delete it in the App. This removes that scan. The camera photo it was made from, and PDF, text or temporary files already made from it, stay in the App's storage until you use Clear My Data.

- **Settings > Clear My Data:** deletes your scans, camera photos, PDF and text files, temporary files and settings, including your WebDAV address, user name, password and its key. Downloaded OCR language files, your ad consent choices, any earned ad-free time and your Remove Ads status stay.

- **Everything the App keeps:** uninstall the App, or clear its storage in your device settings (Settings > Apps > DocScan > Storage > Clear storage). Your purchase stays with the store and is restored when you reinstall and use the same store account.

- **Copies you shared or backed up:** files you shared to other apps or uploaded to your WebDAV server stay where you put them; delete them there.

- **Emails you sent us:** write to us and we will delete them.

We hold none of your scans, texts or settings, so there is nothing on our side to delete for those.

### 10.2 Advertising Choices

Use **Privacy options** (where offered, section 7), reset or delete your Advertising ID in your device settings, or buy Remove Ads, which stops all advertising requests.

### 10.3 Regional Rights

- **European Economic Area, United Kingdom and similar laws:** you have rights of access, rectification, erasure, restriction, portability and objection for personal data we hold, and you may complain to your local data protection authority. The legal basis for ads is your consent where the law requires it.

- **California and other US states:** we do not sell your personal information for money. Where personalised ads count as "sharing" for cross-context behavioural advertising, you can limit this with the choices in section 10.2.

- **India (Digital Personal Data Protection Act, 2023):** you have the right to access, correct and erase personal data we hold, to withdraw consent, and to seek grievance redress. Send grievances to the contact in section 15.

Because we hold none of your scans or settings, most requests concern only the advertising and store data processed by Google, the ad partners or Samsung (section 6), or emails you sent us. Write to us and we will answer, or direct you to the right controller.

## 11. Data Retention

Your scans, files and settings stay on your device until you delete them, use Clear My Data, clear the App's storage or remove the App. Backups on your WebDAV server stay until you delete them there. Emails you send to us are kept only as long as needed to answer them. Google, the ad partners, GitHub and Samsung keep data under their own policies, linked in section 6.

## 12. Security

The App keeps your scans, files and settings in its own storage on your device; the saved WebDAV password is also encrypted with a key held in Android Keystore. Camera photos are kept in the App's own folder in your device storage, which on Android 9 and earlier can be read by other apps that have storage permission. Protect your device with a screen lock, or turn on App Lock. The App allows no unencrypted (HTTP) connections: ads, the consent form, OCR language downloads, the update check and WebDAV backups all use encrypted connections (HTTPS). No method of electronic storage is completely secure, and we cannot guarantee absolute security.

## 13. International Transfers

We do not receive your scans, texts or settings. Google, the ad partners, GitHub and Samsung may process the advertising, download and purchase data described above in countries other than yours, including the United States, under their own safeguards.

## 14. Changes to This Policy

We may update this Privacy Policy. Changes are posted on this page with a revised "Last updated" date.

## 15. Contact Us

TechTenStein Services Private Limited (Techtenstein)  
Email: [contact@techtenstein.com](mailto:contact@techtenstein.com)  
Website: [techtenstein.com](https://techtenstein.com)
