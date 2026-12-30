# Privacy Policy — SafeBite

Effective date: December 30, 2026  
App: SafeBite  
Name on your device: SafeBite: AI Food Allergen & Gluten Scanner  
Developer: TECHTENSTEIN (Techtenstein Services Private Limited)  
Android package: com.techtenstein.safebite  
Contact: [contact@techtenstein.com](mailto:contact@techtenstein.com)

This policy explains what information the SafeBite app ("the app") uses, why, and who receives it. It applies to the versions of the app distributed on Google Play and on Samsung Galaxy Store.

## Summary

- No account: the app has no sign-up or sign-in, and Techtenstein runs no server that receives your data from the app.
- AI scan and chat: the food photo you scan, or the question you type in the assistant, is sent directly from your device to Google's Gemini API to produce the answer.
- Your scan history stays on your device.
- No location: the app does not request location permission.
- Ads: the app shows ads from Google AdMob and the mediation partners listed below (eight in the Google Play version, seven in the Samsung Galaxy Store version), subject to your consent choices.
- The app does not use Firebase and contains no analytics or crash-reporting service of its own.

## Food scans and the AI assistant (Google Gemini)

To scan food, you take a photo with your device's camera or choose one from your device. When you start the scan, the app makes a copy of the photo that is scaled down (at most 1600 pixels on the long side) and saved as a JPEG without any metadata (no location, date or camera details). Only this copy is sent, together with a fixed instruction text, to Google's Gemini API, which returns the food name, likely allergens, ingredients, nutrition estimates and related tips. If the app cannot make this copy (for example for some HEIC photos), nothing is sent.

When you use the AI assistant, the message you type is sent to Google's Gemini API together with a fixed instruction text. Earlier messages of the conversation are not sent again, and the conversation is not saved: it is gone when you leave the assistant. If you report an answer, the report is only marked in the app; it is not sent to us or to anyone else.

These requests go over an encrypted connection (HTTPS) straight from your device to Google; Techtenstein does not receive or store your photos, questions or answers. Google receives the photo copy or message, the instruction text and your IP address, and processes them under the [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms) and [Google's privacy policy](https://policies.google.com/privacy). Depending on how the service is provided, Google may keep prompts and answers for a limited time, for example to detect abuse, and may use them to improve its products, which can include review by people. Please do not put personal or sensitive information (such as names or health records) in photos or messages.

Results are produced by AI and can be wrong or incomplete. Always check the product label, and consult a healthcare professional for medical advice about food allergies.

## Scan history on your device

Each finished scan is saved in the app's private storage on your device: the photo you picked (the original file, including any metadata it contains, for example a location if your camera added one), the food name, the allergens, ingredients, confidence, safety result, the full result text returned by Gemini and the time of the scan. The History and Analysis screens are built from this data on your device. You can delete a scan in History, which removes its record and its photo. Temporary copies of photos you took or picked can remain in the app's cache until the system clears it, you clear the app's storage or you uninstall the app.

If Android backup is turned on for your device, Android may include the scan history (including the saved photos) in your device backup under your Google account. The Remove Ads status and earned ad-free time are excluded from backups.

## Other connections

- Fonts: the app may download a font (Poppins) from Google Fonts the first time it needs it. Google receives your IP address and basic request data, as with any web request ([Google Fonts privacy information](https://developers.google.com/fonts/faq/privacy)).
- The app checks whether your device is online before requesting ads; this check stays on your device.

## Advertising and consent

The free version of the app may show banner, native, interstitial, app-open, rewarded and rewarded interstitial ads through Google AdMob. Rewarded ads are optional: you choose to watch one, for example to hide banner and native ads for one hour. AdMob may also fill ads through these mediation partners included in the app:

- Meta Audience Network (Meta Platforms) — [privacy policy](https://www.facebook.com/privacy/policy/)
- InMobi — [privacy policy](https://www.inmobi.com/privacy-policy)
- Liftoff Monetize (Vungle) — [privacy policy](https://liftoff.io/privacy-policy/)
- Pangle (ByteDance), including the TikTok Business SDK that Pangle bundles — [privacy policy](https://www.pangleglobal.com/privacy/enduser-en)
- Unity Ads (Unity Technologies) — [privacy policy](https://unity.com/legal/privacy-policy)
- Yandex Mobile Ads (Yandex) — [privacy policy](https://yandex.com/legal/confidential/en/)
- BIGO Ads (operated by Empathy Technology Pte. Ltd. (BIGO Ads)) — [privacy policy](https://www.bigoads.com/privacy)
- VK Ads / myTarget (operated by VK), in the Google Play version of the app only — [privacy policy](https://legal.vk.com/documents/privacy_policy_mytarget)

Google and these ad partners can collect and share your IP address, approximate location inferred from the IP address, device information, your device's advertising ID, and app and ad interactions and diagnostics, for showing, personalising and measuring ads and for fraud prevention. In the Google Play version, VK Ads / myTarget, through the MyTracker component built into its SDK, also collects diagnostics and app performance data (such as your Android version, screen type and device information) for analytics and fraud prevention; the app turns off MyTracker's automatic purchase tracking and its location tracking. Yandex Mobile Ads may likewise use diagnostics and app performance data for Yandex's analytics and fraud prevention, and the app turns off Yandex's location tracking. According to Unity, its Unity Ads SDK also collects and shares purchase history (for advertising and analytics), app usage times (for advertising, analytics and fraud prevention) and personal identifiers (for app functionality). See [Google's privacy policy](https://policies.google.com/privacy) and [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites). The app does not ask for location permission, and it does not give the ad partners your photos, scan results, questions or answers.

Google's User Messaging Platform (UMP) asks for your consent where the law requires it (for example in the EEA, the UK and Switzerland), and the app does not start the ads SDK until that check is complete and UMP says ads may be requested. UMP also records US state privacy choices. Where it applies to you, you can review or change your choices at any time with Privacy choices in the app (the Ads button at the top of the Scan screen, shown where it applies). You can also reset or delete your advertising ID in Android Settings.

After the consent check, before the ads SDK starts, and again whenever you change your choices, the app passes your US state privacy choice to Pangle, Unity Ads, Liftoff Monetize and Meta Audience Network. When you have opted out of the sale or sharing of your personal information, or when the stored choice cannot be read correctly, the app tells them you have opted out (for Meta, by turning on Limited Data Use). When no US privacy choice is stored, the app does not set one on your behalf. The app does not set a separate US privacy flag for InMobi.

BIGO Ads and, in the Google Play version, VK Ads / myTarget also receive your US state privacy choice. Unless you own Remove Ads, the app passes them a yes/no flag after the consent check on every launch, and again after you change your choices. It is "no" when you have opted out of the sale or sharing of your personal information under US state privacy laws, or when your choice cannot be read correctly; when no US privacy choice is stored, it is "yes". Where the GDPR or UK GDPR applies, your answers in Google's consent form (UMP) reach the ad partners through the consent signals that the form stores and AdMob passes on.

Yandex Mobile Ads also receives your consent choice. Unless you own Remove Ads, the app passes Yandex a single yes/no consent flag after the consent check on every launch, and again after you change your choices. It is "yes" only when the consent check allows ads, you have not opted out under US state privacy laws, and either the GDPR does not apply to you or you consented to storing information on your device, building an ads profile and personalised ads (TCF purposes 1, 3 and 4). In every other case, for example when your US privacy choice cannot be read, it is "no". The app also tells Yandex that you are not to be treated as a child user, because the app is not directed at children.

## Remove Ads purchase

You can buy an optional one-time "Remove Ads" item (Ads button at the top of the Scan screen). On Google Play the purchase is processed by Google Play Billing; on Galaxy Store it is processed by Samsung In-App Purchase. Techtenstein does not receive your card or payment details, and the app sends no purchase data to any server of ours. The app asks the store whether you own the item, keeps that answer on your device (it is not included in Android backups), and you can restore it with Restore purchase. Once you own Remove Ads, the app does not show the consent form, start the ads SDK or request ads. Google ([privacy policy](https://policies.google.com/privacy)) and Samsung ([privacy policy](https://www.samsung.com/global/privacy/)) process purchase data under their own policies.

## Updates

On Google Play the app uses Google Play's in-app update feature to find out whether an update is required; Google provides it under its own policy. On Galaxy Store the app requests a small version file from GitHub Pages (https://sathvic-kollu.github.io/app-min-versions/com.techtenstein.safebite.json). GitHub receives your IP address and basic request data, as with any web request; no personal data is sent.

## Data kept on your device

Besides your scan history, the app keeps small values in its private storage: whether you own Remove Ads, when earned ad-free time ends, and the consent choices that Google's consent form stores.

## Contacting us

If you email us at contact@techtenstein.com, we receive your email address and what you write, and use them only to reply. We delete support emails within 12 months after the request is resolved, unless a longer period is required by law.

## Sharing and selling

Techtenstein does not sell your personal information for money. Where personalised ads count as "sharing" for cross-context behavioural advertising (also called targeted advertising) under US state privacy laws, you can limit this with the choices in "Advertising and consent" above. Data reaches third parties only as described above (Google, including the Gemini API and Google Fonts, the ad partners, GitHub and the app stores). We may disclose information if required by law.

## Your rights and deleting your data

Because the app has no account and we run no server for it, we do not hold your scans, photos or questions. You can delete individual scans in History. Clearing the app's storage in Android Settings or uninstalling the app removes all data the app keeps on your device, including your scan history and its photos. A copy in your Android device backup is managed in your Google account.

Depending on where you live (for example under the GDPR, UK GDPR, US state privacy laws or India's Digital Personal Data Protection Act), you may have rights to access, correct or delete personal data, to object to or restrict processing, to opt out of the sale or sharing of personal information for targeted advertising, and to withdraw consent. Use Privacy choices in the app for ad consent and email [contact@techtenstein.com](mailto:contact@techtenstein.com) for any other request, including deletion. For data held by Google, an ad partner or Samsung, you can also contact that company directly. You may complain to your local data protection authority.

## Children

The app is intended for a general audience and is not directed to children under 13. We do not knowingly collect personal information from children. If you believe a child has sent us personal information, contact us and we will delete it.

## Security and changes

Data the app keeps on your device is protected by Android's app storage protections. The app's own connections use HTTPS. No method of storage or transmission is completely secure. If our practices change, we will update this policy and its effective date. Questions: [contact@techtenstein.com](mailto:contact@techtenstein.com).
