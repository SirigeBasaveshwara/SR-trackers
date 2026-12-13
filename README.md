# SR Tracker

A native SwiftUI iPhone app for tracking daily activity, expenses, habits, phone wellbeing, and campus reminders.

## Sections

- **Home** — daily overview, saved habit progress, and shortcuts
- **Activity** — daily step count through Core Motion, with a selectable step goal
- **Money** — manually recorded expenses and category budgets
- **Habits** — daily check-ins and custom habits saved on the device
- **Wellbeing** — device battery level, focus session, and a Screen Time status placeholder
- **Campus** — assignments, meetings, internals, projects, and local reminders

The supplied SR logo is used in the app and as the iOS app icon.

## Open in Xcode

1. Open `SRTracker.xcodeproj`.
2. Choose the `SRTracker` scheme and an iPhone simulator or your connected iPhone.
3. Select your Apple development team under **Signing & Capabilities** if Xcode asks.
4. Press **Run**.

The project targets iOS 17 and later. On a physical iPhone, allow Motion access when prompted to read steps. Allow notifications if you want campus reminder alerts.

## Current limitations

- Expenses and habits are stored locally on this device; there is no cloud sync.
- Expenses must be entered manually. iOS apps cannot read other apps' Messages inbox directly.
- Screen Time reports and per-app battery use are not connected; the screen labels this clearly.
- Step counting and battery readings may be unavailable in the iOS simulator; check on a physical iPhone.
- Weekly step history, cloud sync, account sign-in, and automated payment-message import are not implemented.

## App Store preparation status

The Release configuration builds for the iOS Simulator. This does not mean the app is ready to submit. Before App Store submission:

1. Choose a unique bundle identifier owned by the developer account and update both Xcode build configurations and `Info.plist`.
2. Confirm the App Store Connect app record and signing team, then create a signed archive for a physical iPhone target.
3. Exercise steps, local notifications, expenses, custom habits, goal selection, data persistence, and battery status on a physical iPhone; review supported iPad layouts or limit the app to iPhone.
4. Publish a privacy policy that matches the app's local storage and Motion/notification access, add its URL in the app and App Store Connect, and complete Apple's privacy disclosures and age rating.
5. Prepare the App Store description, support and privacy URLs, and current iPhone screenshots. Use TestFlight to check the release archive before submitting it for App Review.

The bundle ID is still `com.example.SRTracker`, so the project cannot be submitted under that placeholder. No App Store Connect record, signed distribution archive, or privacy policy URL has been configured in this project.

See [LEARNING-GUIDE.md](LEARNING-GUIDE.md) for an explanation of the SwiftUI code and project structure.
