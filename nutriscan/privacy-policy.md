# Privacy Policy — NutriScan: AI Calorie Counter

Effective date: December 28, 2026  
App: NutriScan: AI Calorie Counter  
Developer: TECHTENSTEIN (Techtenstein Services Private Limited)  
Android package: com.nutriscan.caloriecounter  
Contact: [contact@techtenstein.com](mailto:contact@techtenstein.com)

This policy explains what information the NutriScan: AI Calorie Counter app ("the app") uses, why, and who receives it. It applies to the versions of the app distributed on Google Play, on Samsung Galaxy Store and on the Apple App Store (iPhone and iPad).

## Summary

- Account: you sign in with Google, Apple or email (Firebase Authentication) to start using the app. We store your email, display name and photo for your account.
- Your food log stays on your device unless you use the optional cloud backup.
- AI features send the data they need to our AI service on Cloudflare only after you agree, and you can turn this off.
- No location: the app does not request location permission.
- Ads: the app shows ads from Google AdMob and the five mediation partners listed below, subject to your consent choices.
- The app uses Firebase Crashlytics, Analytics and Remote Config to keep the app stable; they do not build advertising profiles.

## Account, food log and cloud backup

You sign in with an account to start using NutriScan. When you sign in (Google, Apple or email via Firebase Authentication), we store your email, display name and photo. If you later sign out, you can keep using the app on your device without an account; features that need an account, such as cloud backup and the social features, stay off until you sign in again. Your food history, weight, water, mood, progress photos, streaks and profile are stored on your device. The app also creates its own device ID (a number made from the time it was created, not taken from your device's hardware or advertising ID) and stores it on your device. Premium users can back up their food history to Cloud Firestore and Firebase Storage, private to their account; the backup also contains your account ID, email, display name and this device ID.

Social features (referrals, friends, leaderboard) share your display name, photo and scan count with other users, never your meals.

## AI features

AI features (meal photo and text scans, menu and fridge scans, the health coach, meal plans and insights) send data only after you agree in the AI data-sharing prompt; you can turn this off in Settings. They send what the feature needs: the photos you choose (downsized), your meal descriptions and coach messages, and a summary of your food log, goals and dietary restrictions. This goes over an encrypted connection to our AI proxy on Cloudflare Workers, and the answer is produced by Cloudflare Workers AI ([Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/)). Each request carries your account's Firebase user ID so we can check it and limit usage. If you are signed out, the app instead creates an anonymous Firebase Authentication user ID (no name, email or photo) and uses it only for these AI requests; the AI model does not receive your name, email or account ID. Our backend does not store the photo or text; it keeps only a daily usage counter, deleted after the UTC day ends. AI results are estimates, not medical advice.

## Camera, photos, barcodes, voice and health apps

- Camera: used to photograph meals, labels and barcodes you choose to scan. Text on labels is read on your device (Google ML Kit text recognition).
- Photos: the photo library is used only to pick existing photos you choose to analyse.
- Barcodes: the barcode number is looked up in Open Food Facts ([privacy policy](https://world.openfoodfacts.org/privacy)), which receives the barcode and your IP address.
- Voice input: uses your phone's speech recognition service (the Google speech service on Android, Apple Speech on iPhone and iPad) when you dictate a meal; the microphone is used only while you dictate. Depending on your device and settings, Google or Apple may process the audio on their servers under their own policies.
- Health Connect and Apple Health (optional): if you turn on health sync, the meals (nutrition) and weight you log are written to Health Connect on Android or Apple Health (HealthKit) on iPhone. NutriScan does not read data back from Health Connect or Apple Health, and that data is never uploaded to our servers, used for ads or sold.
- Notifications: reminders you set are scheduled on your device.

## Advertising and consent

The free version of the app shows ads (banner, interstitial, app-open, rewarded and rewarded interstitial ads in the free tier) through Google AdMob. AdMob may also fill ads through these mediation partners included in the app:

- Meta Audience Network (Meta Platforms) — [privacy policy](https://www.facebook.com/privacy/policy/)
- InMobi — [privacy policy](https://www.inmobi.com/privacy-policy)
- Liftoff Monetize (Vungle) — [privacy policy](https://liftoff.io/privacy-policy/)
- Pangle (ByteDance) — [privacy policy](https://www.pangleglobal.com/privacy/enduser-en)
- Unity Ads (Unity Technologies) — [privacy policy](https://unity.com/legal/privacy-policy)

Google and these ad partners can collect and share your IP address, approximate location inferred from the IP address, device information, your device's advertising ID, and app and ad interactions and diagnostics, for showing, personalising and measuring ads and for fraud prevention. See [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites). They do not receive your food log, photos or health data.

Google's User Messaging Platform (UMP) asks for your consent where the law requires it (for example in the EEA, the UK and Switzerland), and the app does not request ads until that check is complete. UMP also records US state privacy choices; the app passes your US choice to the partners that need it set directly (Unity Ads and Liftoff Monetize). Where it applies to you, you can review or change your choices at any time with Privacy choices in the app (Settings > Privacy & ad choices). On iPhone and iPad the app asks for App Tracking Transparency permission before it loads ads; if you do not allow tracking, the device's advertising identifier (IDFA) is not available to Google or the ad partners. You can also reset or delete your advertising ID in Android Settings, or change tracking in iOS Settings > Privacy & Security > Tracking. Premium removes ads.

## Analytics, crash reports and other Google Firebase services

The app uses these Google Firebase services: Firebase Authentication (sign-in), Cloud Firestore and Firebase Storage (account data, optional cloud backup, social features and uploaded images), Firebase Crashlytics (crash reports with device model, OS and app version and an installation ID), Google Analytics for Firebase (app usage events, including ad events such as ad loads, with an app instance ID), and Firebase Remote Config (app configuration). Neither Crashlytics nor Analytics is used to build advertising profiles about you.

Firebase is provided by Google; see [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

## Purchases

Premium is a subscription (monthly or annual). On Google Play it is processed by Google Play Billing; on Galaxy Store by Samsung In-App Purchase; on the App Store by Apple In-App Purchase. Techtenstein does not receive your card or payment details; the app checks with the store on your device whether your subscription is active, and the current version sends no purchase data to our servers. Older versions sent the store's purchase token to a Firebase Cloud Function of ours (validateSubscription), which checked it with the store and saved the premium status (active, product, expiry, store and check time) in your account record; Settings > Delete Account removes that record. You can cancel at any time in the store's subscription settings. Google ([privacy policy](https://policies.google.com/privacy)), Samsung ([privacy policy](https://www.samsung.com/global/privacy/)) and Apple ([privacy policy](https://www.apple.com/legal/privacy/)) process purchase data under their own policies.

## Updates, fonts and store features

To find out whether an update is required, the app downloads a small version file from GitHub Pages (sathvic-kollu.github.io). GitHub receives your IP address and basic request data, as with any web request; no personal data is sent. On Google Play the app can also use Google Play's in-app update and in-app review features, which Google provides under its own policy; on iPhone and iPad the rating prompt is Apple's App Store review prompt.

The app downloads the fonts it displays from Google Fonts (fonts.gstatic.com) the first time they are needed and keeps them on your device. Google receives your IP address and basic request data, as with any web request; no personal data is sent ([Google Fonts privacy FAQ](https://developers.google.com/fonts/faq/privacy)).

## Contacting us

If you use the in-app feedback option or email us at contact@techtenstein.com, we receive your email address and what you write, and use them only to reply. We delete support emails within 12 months after the request is resolved, unless a longer period is required by law.

## Sharing and selling

Techtenstein does not sell your personal information for money. Where personalised ads count as "sharing" for cross-context behavioural advertising (also called targeted advertising) under US state privacy laws, you can limit this with the choices in "Advertising and consent" above. Data reaches third parties only as described above (Google Firebase, Cloudflare, Open Food Facts, Google and the ad partners, Google Fonts, GitHub, the app stores, and Health Connect or Apple Health if you turn it on). Other users see only what the social features show. We may disclose information if required by law.

## Your rights and deleting your data

Settings > Clear All Data erases the data on your device, except this device ID and your reward coin balance, which are kept until you uninstall the app (or, on Android, clear its storage in Android Settings). Settings > Delete Account permanently deletes your account, cloud backup, uploaded images and social records. You can also email us to ask for deletion of your account and its data.

Depending on where you live (for example under the GDPR, UK GDPR, US state privacy laws or India's Digital Personal Data Protection Act), you may have rights to access, correct or delete personal data, to object to or restrict processing, to opt out of the sale or sharing of personal information for targeted advertising, and to withdraw consent. Use Privacy choices in the app for ad consent and email [contact@techtenstein.com](mailto:contact@techtenstein.com) for any other request, including deletion. For data held by Google, an ad partner, Samsung or Apple, you can also contact that company directly. You may complain to your local data protection authority.

## Children

The app is intended for a general audience and is not directed to children under 13. We do not knowingly collect personal information from children. If you believe a child has sent us personal information, contact us and we will delete it.

## Security and changes

Data the app keeps on your device is protected by your phone's app storage protections (Android or iOS). Connections to Firebase and our AI proxy use HTTPS. No method of storage or transmission is completely secure. If our practices change, we will update this policy and its effective date. Questions: [contact@techtenstein.com](mailto:contact@techtenstein.com).
