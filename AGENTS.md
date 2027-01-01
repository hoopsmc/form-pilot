# Form Pilot

Form Pilot helps people complete forms, quizzes and browser games in Chrome or through an Android accessibility service.
Manual mode acts on a request. Auto Fill answers the current page. Auto Fill & Submit can advance through several pages.

## Run and test
- Install with `npm ci`. Run `node build.mjs --no-key` and load the resulting dist folder unpacked at chrome://extensions in developer mode.
- Reload the extension after rebuilding. Choose the run mode in the popup before pressing Alt+Shift+Q.
- Run `npm test` for jsdom units and `npm run e2e` for Chrome against `test-pages/lab/` with a scripted planner.
- The e2e runner's --live option makes paid provider calls. Mock results do not prove provider access.
- For Android use SDK 35, build tools 35.0.0 and Gradle 8.10.2. Keep Java 8 source compatibility. Get explicit permission before accepting licenses, downloading images or starting an emulator. Run `npm run e2e:android` only on an approved debug emulator. Never apply emulator settings to a phone.
- Before every input or capture on a phone, check `topResumedActivity` for the helper or Chrome. Stop on any other app. Check password attributes without imaging secrets. Delete screenshots immediately.
- Rebuild the live harness after packaging. Keep credentials in the local runner. Match shuffled prompts by text with the pane visible, verify browser image requests and review cross-origin data before reuse.

## Where to change behavior
- Start with `docs/ARCHITECTURE.md` and the feature table in `README.md`. Check the latest release and open GitHub issues for current work.
- `TESTING.md` records past coverage and manual cases. A past credit rejection says nothing about the current account.
- Route shortcuts in `src/background/index.ts`. Preserve the single-flight guard across frames.
- Keep the observe/act/verify loop in `src/background/agent.ts` separate from submission in `src/background/autopilot.ts`.
- Check the page's resulting state after input. An event firing does not prove that the control accepted the value.
- Use the lab fixtures and mock planner for regression cases. No repository-specific skills or helper roles are required.

## Release
- Run `npm run package:public` for the key-free ZIP and CRX. Ordinary builds and `npm run package` can embed readable secrets. Stage public artifacts separately. Check staged files, bundled scripts and assets for every provider’s keys, including DeepSeek, before upload.
- Keep local configuration and signing keys private. From `android/` run `gradle assembleRelease` and verify the signed APK.
- Attach the public ZIP as form-pilot.zip and the helper as form-pilot-helper.apk to the GitHub release. Check both downloads against the README.
