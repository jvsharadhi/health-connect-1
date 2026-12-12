# Rural Health Connect (Android / Java)

## Features
- BP manual entry: systolic and diastolic values
- Blood sugar manual entry: fasting, 2-hours-after-meal, random
- Educational explanations and safety prompts
- Local SQLite reading history
- Simple trend charts for BP and sugar
- PDF/JPG/PNG report selection and local file copy
- Sample records inserted on first launch

## Open in Android Studio
1. Extract `RuralHealthConnect.zip`.
2. Open Android Studio.
3. Choose **Open** and select the extracted `RuralHealthConnect` folder (the folder containing `settings.gradle`).
4. Allow Gradle sync to finish. Use JDK 17 if Android Studio asks.
5. If prompted to install Android SDK Platform 35, install it.
6. Press Run and choose an emulator or connect an Android phone with USB debugging enabled.

## Important implementation notes
- This version is Java and uses SQLite on the device. Records and uploaded reports are stored locally on that device.
- The app stores uploaded PDFs/images but does NOT perform OCR or automatically extract report values. Users must type the values from the report manually.
- Sample records are demonstration data and should be deleted before real use.
- Charts display saved readings; they are not clinical predictions.
- Threshold explanations are educational screening guidance, not a diagnosis. Fasting and post-meal values are not interchangeable.
- No cloud sync, login, encryption, clinician portal, or backup is included in this starter version.
- The app is not a medical device. It must be clinically reviewed and privacy/security tested before real-world deployment.
\n## Current starter-version scope\n- App interface is currently English. Kannada, Hindi, Telugu and Tamil UI translation is a planned next enhancement.\n- The trend explanation compares the two most recent saved readings; it is not a medical diagnosis.\n