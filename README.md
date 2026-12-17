# Par - Android Testing Guide

Thank you for testing **Par**.

## Requirements

- Android 8.0 or newer
- Android Health Connect installed
- Internet access
- A Google account or another supported sign-in method
- Approximately 150 MB of available storage

## Install the APK

1. Download the Par APK from the latest release.
2. Open the downloaded file.
3. Android may ask you to allow installs from the app that downloaded it.
4. Tap **Allow**, then tap **Install**.
5. Open the app and follow the onboarding instructions.

Do not download APK files for Par from third-party websites.

## Permissions

Par may ask for:

- **Health Connect:** To read daily step totals
- **Notifications:** To show app reminders
- **Photos:** To allow profile-picture selection

You can change or revoke permissions in Android Settings at any time.

## Test Accounts

Use a unique test account or create a separate account if the app requests sign-in.

Do not enter real passwords or sensitive personal information into test builds.

## Testing Checklist

Please test:

- Sign in and sign out
- Account creation
- Daily step syncing
- Health Connect permissions
- Profile editing
- Profile pictures
- Friend invitations
- Friend requests
- Privacy settings
- Background updates
- App behavior after closing and reopening
- Push-to-background and return-to-app behavior
- Device rotation and app switching
- Unstable or low-connectivity internet

## Report a Bug

Include:

- Android version
- Phone manufacturer and model
- Par app version
- Steps to reproduce the issue
- What you expected
- What actually happened
- Screenshots or a short screen recording
- A screenshot of the relevant error, if shown

Submit issues to the repository’s **Issues** page.

Before opening a new issue, check whether the same bug has already been reported.

## Known Limitations

- This APK is an Android test build intended for internal testing.
- iOS testing is not currently available.
- Test builds may contain incomplete features or known bugs.
- Test accounts and data may be reset during development.
- Health Connect data depends on the health apps installed and their permissions.

## Privacy

Only provide the minimum information required for testing.

Do not post passwords, authentication codes, private keys, personal health data, or private account details in public issues or screenshots.
