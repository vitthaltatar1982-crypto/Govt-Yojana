# शासकीय योजना मित्र (Government Scheme Mitra)

Bilingual Android starter app (Marathi + English) for discovering Central Government and Maharashtra Government schemes.

## Current prototype
- Marathi/English language toggle
- Scheme categories and basic search
- Starter scheme directory with official portal links
- External official sites open in the browser
- Clear notice that this is an independent information app, not a government app

## Build APK using GitHub Actions
1. Create a GitHub repository.
2. Upload the contents of this ZIP (not the ZIP file itself) to the repository.
3. Open **Actions** and run **Build Shaskiya Yojana Mitra APK**.
4. Download the `Shaskiya-Yojana-Mitra-debug-apk` artifact.
5. Extract it and install the APK on your Android phone. Allow installation from that source if Android asks.

## Local build
Requires JDK 17 and Gradle 8.9:
`gradle assembleDebug`

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Important
Scheme eligibility, benefits, documents and deadlines change. The prototype links to official portals and does not make eligibility guarantees. Before public release, verify every scheme entry with the responsible department and add a visible update date and source.
