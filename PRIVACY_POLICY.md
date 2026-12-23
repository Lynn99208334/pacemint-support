# Pacemint Privacy Policy

Effective date: September 16, 2026

Pacemint is a local-first personal planning and progress-tracking application. This policy explains how the app handles information.

## Summary

Pacemint does not automatically send personal data to the developer, does not require an account, does not include advertising or third-party analytics, and does not track users across apps or websites. The app's primary data processing occurs on the user's device.

## Information handled on the device

The app lets users create categories, projects, goals, tasks, metrics, notes, progress entries, weights, and activity history. These records may contain personal planning information or health-adjacent information entered by the user. They are stored locally in the app's SwiftData store and protected by the iOS app sandbox and Data Protection.

The app also stores preferences on the device, including language, appearance, units, notification schedules, App Lock settings, and App Switcher privacy settings.

An unsent "Report a Problem" draft (title, affected feature, and description, with the description limited to 10,000 characters) is kept as plaintext in the app's preferences until it is sent or discarded, and may be included in device backups such as iCloud or computer backups. Attachments are never stored in the draft.

This on-device processing is not data collection under Apple's App Privacy definition because the developer and third parties do not receive or retain the data.

## Notifications and biometric authentication

If the user enables reminders, Pacemint asks iOS to schedule local notifications. Reminder settings and notification content remain on the device. The app does not operate a push-notification server.

If the user enables App Lock, biometric authentication is performed by iOS through LocalAuthentication. Pacemint receives only the success or failure result and never receives, stores, or transmits Face ID, Touch ID, or Optic ID biometric data.

## Reporting a problem

The optional "Report a Problem" feature opens your Mail app with a draft addressed to the developer. The draft contains the title, affected feature, and description you entered, plus the app version, iOS version, device model, and language. Attachments (screenshots or files) are included only if you add them. Nothing is sent unless you review the draft and press Send in the Mail app. The developer receives the email, including your email address, and uses it only to answer and fix the problem. Do not include sensitive information in a report.

## Backups, exports, and imports

Users may explicitly export a JSON backup or metric-entry CSV file. Exported files are plaintext and may contain sensitive information. The user chooses the destination through the system file interface. After export, the selected storage provider and its sharing or synchronization settings control that copy. Pacemint and its developer do not receive the exported file.

Users may select a JSON backup to restore. The app reads and validates the selected file locally, including its format, schema version, checksum, fields, and record references. The file is not uploaded to the developer.

## Data sharing, advertising, and tracking

Pacemint does not sell personal data, share personal data with the developer or data brokers, display advertisements, use advertising identifiers, or combine app data with third-party data for advertising or measurement. No third-party SDKs are integrated in the current version.

## Retention and deletion

Local records remain on the device until the user changes them, replaces them through a verified restore, or deletes the app and its local data. Copies exported by the user must be deleted through the destination provider or Files app selected by the user.

## Security

The app uses the iOS sandbox and the `NSFileProtectionComplete` Data Protection class for its local files. Optional biometric App Lock and App Switcher shielding reduce accidental exposure on an unlocked device. JSON backup checksums detect damage or modification but do not encrypt or authenticate exported files.

No security measure can eliminate every risk. Users should store exported files only in locations whose access and sharing settings they trust.

## Children's privacy

Pacemint is a general personal productivity tool and is not directed to children. The app does not knowingly collect personal information from children or any other users because it does not transmit user records to the developer.

## Changes to this policy

This policy may be updated when the app's data practices or features change. The effective date at the top identifies the current version. Any feature that introduces remote services, accounts, analytics, advertising, or developer-accessible data requires this policy and the App Store privacy answers to be reviewed before release.

## Contact

For privacy questions, email <primevalElite@gmail.com>.
