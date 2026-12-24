# Privacy Policy for Photo Uploader

**Effective Date:** January 5, 2027

---

### 1. Introduction and Identity

This Privacy Policy describes how **Marcel van Heerwaarden**, trading as **True Pine Apps** ("the Developer"), handles personal data within the application **Photo Uploader** ("the App"). The App is a personal utility tool designed to upload photos to Google Photos and organize them into albums based on local directory structures.

As a developer based in the Netherlands, I am committed to protecting your privacy in accordance with the General Data Protection Regulation (GDPR). The Developer is the data controller for the personal data described in this policy.

**Contact:**  
**Marcel van Heerwaarden**, trading as **True Pine Apps**  
KvK: 98723316  
Email: photouploader@truepineapps.com  
Project: https://github.com/truepineapps/photouploader  
Full contact details: https://truepineapps.com/en/imprint

---

*Disclaimer: This application is not officially affiliated with or endorsed by Google LLC. Google Photos is a trademark of Google LLC.*

---

### 2. What Personal Data Is Collected and Why

#### Data the Developer receives

The Developer receives your **Google email address** (and records the date it was registered), technical information such as your IP address, and anything you send when you contact the Developer.

#### Google account email address

Your email address is collected for the following purposes:

- To add you to the authorized testing whitelist in Google Cloud Console, which is required for you to authenticate and use the App.
- To contact you about the status of your access (for example, if your access is withdrawn or for notifications on changes in data usage).

**Legal basis:** Processing your email address is necessary to provide you with access to the App and manage the testing service. The legal basis is [Article 6(1)(b) GDPR](https://gdpr-info.eu/art-6-gdpr/) — processing necessary for the performance of a service at your request.

Where processing is not strictly necessary for the performance of the service — such as sending notifications about access changes — it is based on the Developer's legitimate interest in managing access to the App and ensuring its proper functioning ([Article 6(1)(f) GDPR](https://gdpr-info.eu/art-6-gdpr/)).

#### Technical information

Technical information, such as IP addresses, is processed:

- When the app connects to a True Pine Apps server when checking for updates to this Privacy Policy.
- By Google, when you sign in and upload photos to Google Photos.

**Legal basis:** The Developer processes technical information received through its update service on the basis of its legitimate interest in providing and securing that service ([Article 6(1)(f) GDPR](https://gdpr-info.eu/art-6-gdpr/)).

#### Support messages

If you contact the Developer, your contact details and message are used to answer you. The legal basis is the Developer's legitimate interest in providing support ([Article 6(1)(f) GDPR](https://gdpr-info.eu/art-6-gdpr/)).

#### Data processed on your device

The App reads your Google name, profile picture and email address to show which account is active. It stores sign-in tokens and your settings on your device. The Developer cannot access these.

The Developer does **not** collect passwords, payment data or your location. Location information embedded in your photos goes only to Google Photos (see Section 3).

---

### 3. Photo Processing

When you use the App, your photos are processed locally on your device. The App reads your photo files from your local storage, processes them in memory, and uploads them directly to your own Google Photos account via the Google Photos API. This includes the transmission of all embedded metadata, such as EXIF data and location information, to Google Photos. At no point are your photos stored on, or transmitted to, any server controlled by the Developer.

You can manage, view, and delete your photos directly through Google Photos, according to Google's policies. The Developer never has access to your photo content.

---

### 4. Google API Scopes and Usage

The App requests access to your Google Account to perform the actions required for its core functionality. The following access scopes are used:

- **`photoslibrary.appendonly`** — To upload photos and create albums in your Google Photos library.
- **`photoslibrary.readonly.appcreateddata`** — To track albums and photos created by the App, in order to prevent duplicate uploads.
- **`photoslibrary.edit.appcreateddata`** — To set album covers and organize albums created by the App.
- **`userinfo.profile`** — To display your name and avatar in the App interface, so you can confirm which account is active.
- **`userinfo.email`** — To identify your account, verify your authorization during the testing phase and distinguish between users with identical display names.

The App's use and transfer of information received from Google APIs complies with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

---

### 5. Google Services and Processing

The App uses Google services for authentication and photo management:

- **Google OAuth** — Google authenticates users and manages the authorization process. The App does not receive or store your Google account password.

- **Google Photos API** — The App sends authorized requests to Google to upload photos and manage albums in your Google Photos account.

- **Google Cloud Platform** — The App is registered on Google Cloud Platform, which manages the application's API configuration and OAuth credentials.

Google processes information through its services according to its own terms and privacy policies. This may include authentication metadata and technical or security logs.

The Developer has deliberately chosen not to enable access logging in Google Cloud Platform. This means that no record is kept of when you log in, which photos you upload, or how often you use the App. Combined with Section 3, this means the Developer holds neither your photos nor any record of your activity within the App.

The Developer does not have access to Google's internal service logs and cannot determine their contents or retention periods. The Developer does not control Google's internal data-processing operations.

For further information about Google's processing of personal data, please refer to [Google's Privacy Policy](https://policies.google.com/privacy).

---

### 6. Data Transfers Outside the European Union

Google services for users in the European Economic Area (EEA) are generally provided by Google Ireland Limited. Google LLC is based in the United States. By using the App, your personal data (email address, authentication metadata, and photo content) is processed by Google on servers that may be located outside the EEA.

Google has implemented appropriate safeguards for international data transfers in accordance with GDPR requirements, including participation in the EU-US Data Privacy Framework For more information, see [Google's Privacy Policy](https://policies.google.com/privacy) and [Google's Data Transfer Framework](https://business.safety.google/gdpr/).

Our hosting provider, Junda B.V., also uses subprocessors. Some are US companies or process data outside the EEA, for example for security, back-ups and outgoing email (North America). The safeguards are the EU-US Data Privacy Framework, the European Commission's adequacy decision for Canada and/or Standard Contractual Clauses. Contact us if you want more information or a copy of the safeguards.

---

### 7. Contact with the True Pine Apps Website

The App contacts `photouploader.truepineapps.com` on launch to check whether the Privacy Policy or the Terms of Service have been updated, and downloads the new versions when available.
If the check cannot be completed because of a network issue, the App continues normally and retries the check on a later launch.

The request does not include personal information about your Google account or the photos you upload. However, as with any Internet request, your IP address and technical connection information are transmitted to our server.

We do not use your IP address to track you. Our website is hosted by Junda B.V., which records technical connection information (such as IP addresses) in server logs to keep the website running securely. They process this data on our behalf under strict data protection rules.

Technical information may be retained in server logs for operational and security purposes. The applicable retention periods are described in Section 8.

---

### 8. Data Retention

- **Email address (active whitelist):** Retained for the duration of your active testing access.
- **Email address (after removal from whitelist):** Deleted within **6 months** of removal.
- **OAuth tokens:** Stored locally on your device only; the Developer has no access.
- **Website server logs (including IP addresses):** Archived monthly and deleted at the end of the following month, so kept for at most about two months. Copies in the hosting provider's back-ups may remain for a limited additional period until overwritten.
- **Support messages:** Deleted within **12 months** after your question has been resolved.
- **Settings on your device:** Kept until you delete them. Uninstalling the App may not remove them; contact us if you need help.

Note on email retention: We keep your email address only as long as needed to manage your access or resolve any testing access issues.

---

### 9. Special Provisions for the Testing Phase

Because the App currently has "Testing" status in Google Cloud Console, the following conditions apply:

- **User Limit:** Google restricts the testing phase to a maximum of 100 test users.
- **User List Management:** The list of authorized users is managed manually. When all places are used, no new users can be added. Access may be withdrawn, for example when testing ends.
- **Signing in again:** During testing, Google ends your authorization after 7 days, so you will need to sign in again.
- **Notification:** If your access is withdrawn, you will receive a short notification to your Google email address.
- **Re-application:** If your access was withdrawn, you can contact the Developer to ask for access again.

---

### 10. Data Security

- **Local Processing:** Photos are processed locally on your device and uploaded directly to Google Photos. They are never stored on servers controlled by True Pine Apps. Because the Developer has no access to your photo content, no data is used for advertising, profiling, or to train artificial intelligence (AI) models. Please be aware that once your photos are stored at Google, their use is governed by [Google’s Privacy Policy](https://policies.google.com/privacy).
- **Network Communication:** Communication with Google services and the True Pine Apps update server takes place over HTTPS.
- **Authentication:** The App uses Google's OAuth 2.0 authorization mechanism. Your Google account password is entered directly on Google's authentication pages and is never accessible to the Developer.
- **Authentication Token Storage:** OAuth refresh tokens are stored locally on your device. They are not transmitted to servers controlled by True Pine Apps.
- **Data Minimisation:** The App requests only the Google API permissions necessary for its stated functionality. The Developer does not use your photos or Google account data for advertising, profiling or AI training.
- **Automated Decision-Making:** The App does not use automated decision-making or profiling as defined under [Article 22 GDPR](https://gdpr-info.eu/art-22-gdpr/).

---

### 11. Data Protection Impact Assessment

The Developer has assessed whether a Data Protection Impact Assessment (DPIA) is required under [Article 35 GDPR](https://gdpr-info.eu/art-35-gdpr/).

Given that:

- The App processes photos locally and transmits them directly to the user's Google Photos account.
- The Developer does not receive or have access to photo content.
- The Developer collects and retains Google account email addresses for testing access management.
- The App's update check connects to the True Pine Apps server, where technical information may be processed by the hosting provider.

The processing is not considered likely to result in a high risk to your rights and freedoms. A formal DPIA has therefore not been conducted. This assessment will be revisited if the functionality of the App changes materially.

---

### 12. Your Rights Under the GDPR

Under the GDPR, you have the following rights regarding your personal data. To exercise any of these rights, contact the Developer at **photouploader@truepineapps.com**.

- **Right to Access ([Article 15](https://gdpr-info.eu/art-15-gdpr/)):** You may request a copy of the personal data held about you. This includes your Google account email address, the date it was registered, any support messages, and technical data about you that can be identified. You may also request the additional information about the processing required under Article 15 GDPR.
- **Right to Rectification ([Article 16](https://gdpr-info.eu/art-16-gdpr/)):** You may request correction of inaccurate personal data held by the Developer, such as an incorrect Google account email address.
- **Right to Erasure ([Article 17](https://gdpr-info.eu/art-17-gdpr/)):** You may request that your email address be removed from the testing whitelist. Note that removal also means you will no longer be able to use the App, as your email address is required for authentication.
- **Right to Restriction of Processing ([Article 18](https://gdpr-info.eu/art-18-gdpr/)):** In certain cases you may request that the Developer keeps your data but stops using it. If this applies to your email address, your test access may be suspended during the restriction.
- **Right to Object ([Article 21](https://gdpr-info.eu/art-21-gdpr/)):** You may object, for reasons relating to your situation, to processing based on legitimate interest.
- **Right to Data Portability ([Article 20](https://gdpr-info.eu/art-20-gdpr/)):** You may request the data you provided for using the App, such as your email address, in a commonly used digital format.
- **Right to Revoke Google Access:** You can revoke the App's access to your Google account at any time via your [Google Security Settings](https://myaccount.google.com/permissions).
- **Right to Lodge a Complaint:** You have the right to lodge a complaint with the Dutch Data Protection Authority (*Autoriteit Persoonsgegevens*) at [autoriteitpersoonsgegevens.nl](https://www.autoriteitpersoonsgegevens.nl).

The Developer will respond to any rights request within **one month** of receipt, as required by [Article 12(3) GDPR](https://gdpr-info.eu/art-12-gdpr/).

---

### 13. Changes to This Policy

If this Privacy Policy is updated in a material way, the Developer will notify active testers in the App and by email at least **14 days before** the changes take effect. To enable in-app notifications, the App performs the update check described in Section 7 on launch.

The updated policy will also be published at [photouploader.truepineapps.com](https://photouploader.truepineapps.com) with a revised effective date.
Where required by applicable law, the Developer will obtain any necessary additional consent before implementing changes to the processing of personal data.

---

### 14. Contact Information

For questions about this policy or to exercise your rights, contact:

**Marcel van Heerwaarden**, trading as **True Pine Apps**  
KvK: 98723316  
Email: photouploader@truepineapps.com  
Project: https://github.com/truepineapps/photouploader  
Full contact details: https://truepineapps.com/en/imprint
