# Privacy Policy — ShowMeThe$

**Last updated: 9 March 2026**

This Privacy Policy describes how ShowMeThe$ ("the app") handles your information. The app is designed as a private, on-device personal finance tracker.

---

## 1. Data We Collect and Store

ShowMeThe$ stores the following data **locally on your device only**:

- Financial transactions (date, type, category, amount, optional note)
- Assets and debts (names, values, interest rates, payment history)
- Budget goals and spending categories
- Net worth snapshots
- Profile names
- App preferences (dark mode, biometric lock setting)

**None of this data is transmitted to any server or third party.**

---

## 2. Data Storage and Security

All data is stored in an encrypted database on your device using AES-256 encryption (SQLCipher). The encryption key is generated uniquely per installation and protected by the Android Keystore. It is never accessible to us or transmitted anywhere.

---

## 3. Biometric Authentication

If you enable biometric lock, the app uses Android's built-in biometric authentication system (fingerprint or face unlock). The app does not access, store, or transmit any biometric data — this is handled entirely by your device's operating system.

---

## 4. ETF and Stock Prices

When you add ETF or stock assets, the app queries publicly available price data from Yahoo Finance. This request contains only the stock ticker symbol (e.g. "VAS.AX"). No personal information or financial data is included in these requests.

---

## 5. Crash Reporting

The app uses Firebase Crashlytics to automatically report crash logs when the app encounters an unexpected error. Crash reports may include:

- Device model and Android version
- App version
- A stack trace of the crash

Crash reports do **not** include any of your financial data, profile names, or personally identifiable information. You can review Google's Firebase privacy policy at [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy).

---

## 6. CSV Export

When you export data as CSV, the file is created on your device and shared using Android's standard share mechanism. We do not receive or store the exported file. Where you send it is entirely your choice and responsibility.

---

## 7. Data Sharing

We do not sell, rent, share, or transmit your personal or financial data to any third party, except as described in Section 5 (crash reporting).

---

## 8. Data Deletion

All your data is stored on your device. You can delete it at any time by:

- Deleting individual transactions, assets, or debts within the app
- Deleting a profile (removes all associated data)
- Clearing app data via **Android Settings → Apps → ShowMeThe$ → Storage → Clear Data**
- Uninstalling the app

---

## 9. Children's Privacy

This app is not directed at children under the age of 13 and does not knowingly collect data from children.

---

## 10. Changes to This Policy

If this policy is updated, the "Last updated" date at the top of this page will be revised. Continued use of the app after changes constitutes acceptance of the revised policy.

---

## 11. Contact

If you have questions about this privacy policy, please open an issue at the app's GitHub repository.
