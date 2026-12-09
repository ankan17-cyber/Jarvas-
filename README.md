# JARVIS Android starter project

## Phone-only cloud build

1. Download and extract `JARVIS_Android_Starter_Project.zip` on your Android phone.
2. In Chrome, create/sign in to a GitHub account: https://github.com/
3. Create a **new public repository** named `jarvis-android` (public is simplest for GitHub Actions; do not upload API keys).
4. In the repository, choose **Add file > Upload files** and upload the extracted project files and folders. Make sure `.github/workflows/android-apk.yml` is included. If the Android file picker hides dot-folders, create the workflow on GitHub directly:
   - Add file > Create new file
   - Filename: `.github/workflows/android-apk.yml`
   - Paste the workflow content from this project's `.github/workflows/android-apk.yml`
   - Commit the file.
5. Commit the uploaded project to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build JARVIS APK**, then **Run workflow** if it has not started automatically.
7. Wait for the workflow to finish with a green check.
8. Open the completed run, scroll to **Artifacts**, and download `JARVIS-debug-APK`.
9. Extract the downloaded artifact ZIP, tap `app-debug.apk`, and allow Chrome/Files to install unknown apps if Android asks.

## Required service keys
- Picovoice AccessKey: https://console.picovoice.ai/
- OpenAI API key: https://platform.openai.com/api-keys

Enter the two keys only inside the installed JARVIS app. Never commit keys into GitHub or send them in chat.

## Notes
- This starter uses the built-in Porcupine `JARVIS` keyword. Say **“Jarvis”**, not “Hey Jarvis”.
- The GitHub Actions workflow builds a **debug APK**. It is suitable for testing, not a Play Store release.
- The project has not been built or device-tested in this environment. A cloud build may reveal compatibility issues that need correction.
- Android may restrict microphone foreground services. Start the service while the app is open and keep its persistent notification enabled.
- Bengali speech recognition depends on the phone's installed speech-recognition service. AI replies are instructed to follow the language used by the speaker.
- This prototype sends user speech text to OpenAI for responses. API use may incur charges. Directly embedding an OpenAI API key in a client app is not secure for a production app; a backend proxy is recommended.
