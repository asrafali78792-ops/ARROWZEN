# ArrowZen — first playable prototype

This is an early browser-playable arrow puzzle prototype and Android packaging starter.

## Play locally
Open `index.html` in a modern browser. No server is required for basic play.

## Android APK build (cloud)
1. Create a GitHub account/repository and upload the contents of this folder.
2. Commit the files to the `main` branch.
3. Open the repository's **Actions** tab.
4. Allow GitHub Actions if prompted. Run **Build ArrowZen Android APK** using **Run workflow**.
5. When the workflow succeeds, open its run and download the `ArrowZen-debug-apk` artifact.
6. Extract the ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that source.

This first APK is a debug/testing build, not a Play Store release. Do not share it as a production app. The workflow creates the Android wrapper in the cloud; no Android Studio is needed locally.

## Prototype controls
- Tap an arrow to try to clear it.
- Blocked arrows show feedback.
- Hint suggests an available move.
- Restart resets the level.
- Level select unlocks as levels are cleared.
- Theme button switches light/dark appearance.

## Current limitations
- This is a proof-of-concept, not a finished commercial game.
- It currently includes 10 small generated boards and simple straight-arrow logic.
- Level generation and solvability need more rigorous automated testing before expanding content.
- No accounts, ads, payments, analytics, or network features are included.
- App icon, sound, vibration, accessibility polish, device testing and release signing are not included yet.

## Important
Use original graphics, sounds and level layouts. Keep this project backed up. Never upload signing keys, passwords or private tokens to AI chats or public repositories.
