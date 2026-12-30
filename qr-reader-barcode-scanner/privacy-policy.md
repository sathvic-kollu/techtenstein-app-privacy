# Privacy Policy — QR Reader & Barcode Scanner

**Effective date:** 29 December 2026  
App: QR Reader & Barcode Scanner  
Name on your device: QR & Barcode Scanner  
Developer: TECHTENSTEIN (Techtenstein Services Private Limited)  
Android package: app.qrreader.barcodescanner  
Contact: [contact@techtenstein.com](mailto:contact@techtenstein.com)

This policy explains what information the QR Reader & Barcode Scanner app ("the app") uses, why, and who receives it. It applies to the versions of the app distributed on Google Play and on Samsung Galaxy Store, from version 5.0.

## Summary

- No account: the app has no sign-up or sign-in, and Techtenstein runs no server that receives your data from the app.
- Scanning, creating codes and reading text from a business card happen on your device. The codes you scan or create, your history and your wallet cards are kept on your device. The app does not upload them.
- No location: the app does not request location permission, and it has no access to your contacts or calendar.
- Ads: the app shows ads from Google AdMob and the mediation partners listed below (eight in the Google Play version, seven in the Samsung Galaxy Store version), subject to your consent choices.
- No analytics or crash-reporting service of its own is built into the app (no Firebase). The ad software includes analytics components: Yandex AppMetrica (both versions) and MyTracker (Google Play version only); see "Advertising and consent".

## Scanning, codes and permissions

- Camera: used only to read QR codes and barcodes in real time. Camera frames are decoded on your device. The app does not record, save or send camera images or video.
- Scan from an image: you pick a picture yourself with Android's picker, and the app reads the code in it on your device. The app has no permission to read your photo library and does not upload your pictures.
- Scan a business card: you pick a photo of a card or take one with the camera, and Google ML Kit text recognition, which runs on your device through Google Play services, reads the name, phone number and email address. The app then opens Android's "add contact" screen with these fields filled in, and you decide whether to save the contact. The app itself cannot read or write your contacts. According to Google, ML Kit may contact Google for model updates and send performance and usage metrics to Google ([ML Kit terms](https://developers.google.com/ml-kit/terms)).
- Acting on a scanned code: for an event or a contact, the app opens your calendar or contacts app with the details filled in, and that app saves them only if you confirm. For an email, SMS, phone number, map location or link, the app opens the matching app. Before a web link opens, the app shows you the full address, with warnings from an offline check on your device that looks for signs of a misleading link (no network and no outside service is used for this check).
- Wi-Fi codes: if you choose to connect to a network from a scanned Wi-Fi code, the network name and password are handed to Android, which adds the network (on Android 11 and later through Android's own confirmation screen). If that is not possible, the app copies the password to your clipboard and opens Android's Wi-Fi settings. This is why the app lists the Wi-Fi state permissions.
- Storage (Android 10 and older only): to save a code image you created or scanned. Saved images go to the QRCodes folder in your device's Pictures folder (Android 10 and later) or in your device storage (Android 9 and older). These are your files: they stay when you uninstall the app.
- Notifications (optional, Android 13 and later): the app asks from your second session on, to show a daily reminder about your scan streak. The reminder is scheduled on your device; no push server is used. You can turn it off in the app's Settings or in Android's settings.
- Vibration and sound: feedback when a code is read, which you can turn off in Settings.
- Installed apps: to create a code for one of your apps, the app shows the apps on your device that it is allowed to see (apps with a launch screen). The list is used on your device and is not sent anywhere.
- Quick Settings tile and home-screen widget: shortcuts that open the scanner.
- Internet: used for ads, the consent form, purchases and the update check.
- Advertising ID and Android ad attribution and topics (Privacy Sandbox): added by the Google Mobile Ads software and used only for ads as described in "Advertising and consent". They follow your consent choices and your device's settings.

The app keeps these in its private storage on your device:

- History: each code you scan, and each code you create, is saved with its content and type (for example a link, a contact card, or a Wi-Fi network name and password). You can search it, mark favourites, and delete entries one at a time or several at once (Select all is available).
- Card wallet: the names and code values of the cards you add.
- Settings: vibration, sound, dark mode, reminders, your chosen code colour and logo, your scan streak, when the app may ask for a review, your ad choices and the 24-hour Pro tools access you earned with a rewarded ad.
- Remove Ads status: a local copy of the store's answer about your purchase.
- Business card photos: a photo you take of a business card is saved as a PIC_ image file. On Android 10 and later it is kept in the app's own folder and removed when you uninstall the app; on Android 9 and older it is saved in the shared QRCode folder on your device storage, where it stays until you delete it, also after uninstalling the app.

Nothing in this list is sent to us, and the app does not add it to ad requests. If Android backup is turned on for your device, Android may include your history, wallet cards and settings in your device backup under your Google account. The app's current Remove Ads records are excluded from backup and device-to-device transfer. An older Remove Ads flag stored with the app's settings can still be restored from a backup; on the new device the app then treats Remove Ads as active until the store answers, and the store's answer decides (without a connection, the restored flag stays in use).

Backup and export (optional): Tools > Backup creates a file with your scan and create history, and Settings > Export creates a CSV file of it. The app hands the file to Android's share screen, and you choose where it goes. We do not receive it. Restore reads a backup file you pick.

## Advertising and consent

The free version of the app shows ads (banner, interstitial, app-open, native, rewarded and rewarded interstitial ads) through Google AdMob. AdMob may also fill ads through these partners included in the app (eight in the Google Play version, seven in the Samsung Galaxy Store version):

- Meta Audience Network (Meta Platforms) — [privacy policy](https://www.facebook.com/privacy/policy/)
- InMobi — [privacy policy](https://www.inmobi.com/privacy-policy)
- Liftoff Monetize (Vungle) — [privacy policy](https://liftoff.io/privacy-policy/)
- Pangle (ByteDance), including the TikTok Business SDK that Pangle bundles — [privacy policy](https://www.pangleglobal.com/privacy/enduser-en)
- Unity Ads (Unity Technologies) — [privacy policy](https://unity.com/legal/privacy-policy)
- Yandex Mobile Ads (Yandex), including its Yandex AppMetrica analytics component (both versions) — [privacy policy](https://yandex.com/legal/confidential/en/)
- BIGO Ads (operated by Empathy Technology Pte. Ltd. (BIGO Ads)) — [privacy policy](https://www.bigoads.com/privacy)
- VK Ads / myTarget (operated by VK; Google Play version only) — [privacy policy](https://legal.vk.com/documents/privacy_policy_mytarget)

Google and these ad partners receive your device's advertising ID, your IP address and device information. They also collect approximate location estimated from the IP address, app and ad interactions, and diagnostics. They use this data to show, personalise and measure ads and to prevent fraud. In the Google Play version, VK Ads / myTarget, through the MyTracker component built into its SDK, also collects diagnostics and app performance data (such as your Android version, screen type and device information) for analytics and fraud prevention. The app turns off MyTracker's purchase tracking and location tracking and gives it no tracker key, and it removes the install-referrer access that MyTracker would add. In both versions, Yandex Mobile Ads includes Yandex AppMetrica, Yandex's analytics component, which likewise collects diagnostics, crash and app performance data (such as your Android version and device information) for Yandex's analytics and fraud prevention. According to Unity, its Unity Ads SDK also collects and shares purchase history (for advertising and analytics), app usage times (for advertising, analytics and fraud prevention) and personal identifiers (for app functionality). See [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).

The app does not have location or phone-state permission, so ad partners cannot read your device's location or phone details through the app. The app does not give ad partners the codes you scan or create, your history or your wallet cards.

Where ads appear:

- A banner at the bottom of the scan result screen, the code-creation forms, the business card screen and the installed-apps screen. Never on the camera scan screen.
- One native ad, in a card marked as an advertisement, on the History screen, only when your history has entries.
- An interstitial ad may appear right after you save a code image, over the same screen: never in your first session, at most 3 per session, and at least 3 minutes after the previous full-screen ad.
- Instead of that interstitial, the app may offer a rewarded interstitial ad after you save a code image: a message states the reward (24 hours of the Pro tools) and you can choose Skip; the ad starts only after "Watch" or a visible 5-second countdown. At most once per session, never in your first session and never while your Pro tools access is active.
- A rewarded ad starts only if you tap "Watch an ad" on a locked Pro tool (design and bulk creation), for 24 hours of the Pro tools.
- An app-open ad may appear when you come back to the app after at least 30 seconds away: at most once an hour, never in your first session, never when you come back within 30 minutes of something the app opened for you (such as a browser, the share screen or the store), and never over the splash, onboarding, camera or Pro tools screens.

Google's User Messaging Platform (UMP) asks for your consent where the law requires it (for example in the EEA, the UK and Switzerland). The app requests ads only when UMP says that your choices allow it. On each launch this happens only after the consent check has ended. Your answers reach the ad partners through the consent signals that the form stores and AdMob passes on. UMP also records US state privacy choices. When such a choice is stored, the app passes it to Pangle, Unity Ads, Liftoff Monetize and Meta Audience Network (as Limited Data Use), before Google's advertising software starts, after you change your choices and when a late consent answer arrives. Where it applies to you, you can review or change your choices at any time with Privacy options (ads consent) in the app's Settings; ads stop at once if your new choice no longer allows them. You can also reset or delete your advertising ID in Android Settings. Buying Remove Ads stops ads.

BIGO Ads and, in the Google Play version, VK Ads / myTarget receive your US state privacy choice as a yes/no flag on every launch, after you change your choices and when a late consent answer arrives. It is "no" when you have opted out of the sale or sharing of your personal information under US state privacy laws, when your choice cannot be read, or when this launch's consent check has not succeeded (for example before it finishes, or after a timeout, an error or an offline start). Otherwise it is "yes", also when no US state choice is stored.

Yandex Mobile Ads receives a single yes/no consent flag on every launch after the consent check has ended, and again after you change your choices or a late consent answer arrives. It is "yes" only when the consent check allows ads, you have not opted out under US state privacy laws, and either the GDPR does not apply to you or you consented to storing information on your device, building an ads profile and personalised ads (TCF purposes 1, 3 and 4). In every other case it is "no". The app also tells Yandex that you are not to be treated as a child user, because the app is not directed at children. Yandex Mobile Ads and VK Ads / myTarget do not start on their own when the app opens; AdMob starts them only when it requests an ad from them, after the consent check.

If Remove Ads is active, the app does not run the consent check and makes no advertising requests. If you buy or restore Remove Ads, or withdraw consent, while the app is open, loaded ads are removed.

## Analytics and crash reports

The app contains no analytics or crash-reporting service of its own (no Firebase), and Techtenstein receives no analytics or crash reports from the app. The ad software includes analytics components run by the ad partners: Yandex AppMetrica (in Yandex Mobile Ads, both versions) and MyTracker (in VK Ads / myTarget, Google Play version only). They collect the data described in "Advertising and consent" for those companies' own analytics and fraud prevention.

## Remove Ads purchase

You can buy an optional one-time "Remove Ads" item, which also unlocks the Pro tools. On Google Play the purchase is processed by Google Play Billing; on Galaxy Store it is processed by Samsung In-App Purchase. Techtenstein does not receive your card or payment details, and there is no purchase server of ours. The app asks the store whether you own the item when it starts, when you come back to it and when you tap Restore purchase, keeps that answer on your device, and restores it after you reinstall. Google ([privacy policy](https://policies.google.com/privacy)) and Samsung ([privacy policy](https://www.samsung.com/global/privacy/)) process purchase data under their own policies.

## Updates and Google Play features

To find out whether an update is required, the Samsung Galaxy Store version downloads a small version file from GitHub Pages (sathvic-kollu.github.io); GitHub receives your IP address and basic request data, as with any web request. The Google Play version uses Google Play's in-app update feature instead. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). The Google Play version may also show Google Play's in-app review prompt, provided by Google under its own policy; the Galaxy Store version shows none.

All connections the app makes use encrypted HTTPS. The only exception is traffic to the device itself (127.0.0.1), which some ad software uses to play ads it has already downloaded; it never leaves your device.

## Contacting us

If you email us at contact@techtenstein.com, we receive your email address and what you write, and use them only to reply. We delete support emails within 12 months after the request is resolved, unless a longer period is required by law.

## Sharing and selling

Techtenstein does not sell your personal information for money. Where personalised ads count as "sharing" for cross-context behavioural advertising (also called targeted advertising) under US state privacy laws, you can limit this with the choices in "Advertising and consent" above. Data reaches third parties only as described above (Google and the ad partners, the app stores and the services named in this policy). We may disclose information if required by law.

## Your rights and deleting your data

Delete history entries in the History screen, and wallet cards in the Card wallet. Clearing the app's storage in Android Settings (Apps > QR & Barcode Scanner > Storage > Clear storage) or uninstalling the app removes everything the app stored in its private storage on your device. Code images you saved to the QRCodes folder and backup or export files you shared are your own files; delete them in your gallery or file manager. You can turn off or delete Android backups in your Google account.

Depending on where you live (for example under the GDPR, UK GDPR, US state privacy laws or India's Digital Personal Data Protection Act), you may have rights to access, correct or delete personal data, to object to or restrict processing, to opt out of the sale or sharing of personal information for targeted advertising, and to withdraw consent. Use Privacy options in the app for ad consent and email [contact@techtenstein.com](mailto:contact@techtenstein.com) for any other request, including deletion. For data held by Google, an ad partner or Samsung, you can also contact that company directly. You may complain to your local data protection authority.

## Children

The app is intended for a general audience and is not directed to children under 13. We do not knowingly collect personal information from children. If you believe a child has sent us personal information, contact us and we will delete it.

## Security and changes

Data the app keeps on your device is protected by Android's app storage protections. Your history can contain sensitive content, such as Wi-Fi passwords from scanned codes; protect your device with a screen lock, and treat backup and export files with care. No method of storage or transmission is completely secure. If our practices change, we will update this policy and its effective date. Questions: [contact@techtenstein.com](mailto:contact@techtenstein.com).
