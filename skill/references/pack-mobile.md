# Mobile Pack (M)

Active for Expo, React Native, native iOS or Android.

---

## PHASE 2: Leaks

### M2.1 Secrets in the app binary `[F]`
**Risk:** critical
**Why:** IPA and APK files are downloadable and openable, and the JS bundle sits inside them in plain text. "It is a mobile app, nobody will look" is false; looking is easier than on the web.
**FIND:** produce a production bundle (`expo export`, an EAS build artifact, or the `.apk`/`.ipa`) and search it for `EXPO_PUBLIC_` variables, the `extra` block from `app.json` or `app.config`, hardcoded keys, `-----BEGIN`, `service_role`, database connection strings, signing secrets, admin hostnames and internal server paths. Check `eas.json` for inline keys or tokens.
**FIX:** move anything that must stay secret to the server. `EXPO_PUBLIC_` is only for values that are genuinely public. Put a secret reference or a file path in `eas.json`, never a value.
**VERIFY:** search the bundle for the first six characters of the value; nothing should match. Revoke and reissue every key found. The full `EXPO_PUBLIC_` list goes into the report with a one-sentence justification each: "safe on-device because ...".

### M2.2 Signing material
**Risk:** critical
**Why:** if a `.p8`, `.p12`, keystore or provisioning profile lands in the repo, someone else can publish under your name.
**FIND:** search `git ls-files` for `*.p8`, `*.p12`, `*.jks`, `*.keystore`, `*.mobileprovision`, `AuthKey_*`, `google-services.json`, `GoogleService-Info.plist`. Also look for their paths and passwords in CI config and `eas.json`. Does `.gitignore` cover those patterns.
**FIX:** remove from the repo, add to `.gitignore`, move into a secret manager. Revoke and reissue any leaked signing key.
**VERIFY:** `git ls-files` returns nothing, and `git check-ignore -v` names a rule per pattern. The history sweep (C2.3) covers these patterns too.

---

## PHASE 4: Silent leaks

### M4.1 On-device storage `[F]`
**Risk:** high
**Why:** `AsyncStorage` is unencrypted. It is readable in device backups and on a rooted device. A session token does not belong there.
**FIND:** extract every write to the device (`AsyncStorage`, `SecureStore`, `MMKV`, `UserDefaults`, `SharedPreferences`, the filesystem). For each key, what is stored: session token, refresh token, personal data, health data, payment details, identity numbers.
**FIX:** move tokens and authentication material into Keychain or Keystore (`expo-secure-store`). Do not keep personal data on the device unless it is required. **Warning:** `SecureStore` is a native module; if it is added later and the JS ships over the air to an older build, the app crashes on launch. See M6.3.
**VERIFY:** open the app's data directory on a device or simulator and list the stored keys. No token in plain text.

### M4.2 Network security
**Risk:** high
**Why:** any remaining cleartext connection lets someone in the middle read the token. Exceptions opened during development get forgotten before release.
**FIND:** ATS exceptions on iOS (`NSAllowsArbitraryLoads`, per-domain exceptions) and `usesCleartextTraffic` plus the network security config on Android. Hardcoded `http://` addresses in the code. Any setting that disables certificate validation.
**FIX:** remove every exception and fix the `http://` addresses. If a development exception is required, confine it to the development configuration.
**VERIFY:** `grep -rn "http://" <source>` shows only acceptable hits. Run the app behind a proxy and confirm all traffic is encrypted.

### M4.3 Deep links and URL schemes
**Risk:** high
**Why:** a deep link enters the app at an abnormal point. If the parameters are not validated, another app or a web page can trigger it.
**FIND:** every declared scheme and universal or app link. For each: are the parameters validated, what happens with no session, what happens with invalid parameters, does it trigger an action (payment, deletion, account linking). Apply the same lens to the screens notification taps open.
**FIX:** validate parameters, send unauthenticated opens to the sign-in gate, fall back to home on invalid input. A deep link alone must not perform a state-changing operation.
**VERIFY:** open every deep link with and without a session (`npx uri-scheme open`). Try invalid and oversized parameters; nothing may crash.

### M4.4 Screen, clipboard and notification leaks
**Risk:** medium
**Why:** a screen showing sensitive data gets snapshotted by the OS when the app backgrounds, and that snapshot appears in the task switcher. Notification previews are readable on the lock screen.
**FIND:** screens that show sensitive data (payment, identity, health, message content). Is there a mask on backgrounding. How much of a notification is visible on the lock screen. Are sensitive values copied to the clipboard cleared. If a `WebView` is used, is `originWhitelist` narrowed and what does the JS bridge expose.
**FIX:** mask sensitive screens on background, use summary text in notifications, expire clipboard content, narrow the `WebView` origin list.
**VERIFY:** leave the app on a sensitive screen and open the task switcher; the content must not be visible.

---

## PHASE 5: Performance

### M5.1 Cold start and bundle size `[F]`
**Risk:** medium
**Why:** an app that starts slowly gets deleted, and the larger the download the lower the install rate.
**FIND:** time from cold start to first usable screen (three runs, real device). Download size. Synchronous work at startup: storage reads, font loading, network requests, and when the splash screen is dismissed.
**FIX:** defer everything not needed at startup. Paint first from cache and finish the network request in the background. Strip unused assets from the bundle.
**VERIFY:** before/after cold start time and bundle size go into the report.

### M5.2 Render and lists `[F]`
**Risk:** medium
**Why:** unnecessary renders break the sense of smoothness, and an unvirtualized long list produces jank directly.
**FIND:** do context providers create a new object on every render. Are long lists virtualized or drawn all at once. Are `key` values stable. Are heavy child components memoized. How many renders occur during one interaction.
**FIX:** memoize context values, virtualize lists, use stable keys, wrap heavy components.
**VERIFY:** render count for one interaction, measured before and after.

### M5.3 Animation thread
**Risk:** medium
**Why:** the whole point of the animation library is that it runs on the UI thread. An animation that falls back to JS stutters on the first slow request.
**FIND:** every animation usage. Any animation driven from JS (`setInterval`, `requestAnimationFrame` by hand), `useNativeDriver: false`, or frequent calls back into JS from inside an animation. Timer-based counters and looping visuals are the usual offenders.
**FIX:** move hand-driven animations onto the native driver or into a worklet.
**VERIFY:** scroll a heavy list while an animated screen is open; it must not stutter. Take a frame-rate measurement on device.

### M5.4 Image and media assets `[F]`
**Risk:** medium
**Why:** a wrongly sized image inflates both the bundle and memory; unmanaged video caching fills the disk.
**FIND:** size and resolution of every image and video against the size it is displayed at. Cache policy for remote images. Poster frames and preload behaviour for video.
**FIX:** resize oversized assets, ship multiple resolutions, set the cache policy, add poster frames.
**VERIFY:** memory use of a list screen, measured before and after.

### M5.5 Timers, subscriptions and battery
**Risk:** medium
**Why:** an uncleaned timer or subscription keeps running after the screen is gone; it costs battery and memory and sometimes crashes.
**FIND:** every `setInterval`, `setTimeout`, event listener, app-state subscription, location and sensor subscription, and audio or video player instance. Does each have a cleanup. What happens when the app backgrounds. Is the background work genuinely necessary.
**FIX:** clean up every subscription. Stop timers on background and recompute from wall-clock time on return.
**VERIFY:** start a timer or session, navigate away, come back. The value must be correct and no second timer may be running.

---

## PHASE 6: Launch day

### M6.1 Store compliance `[F]`
**Risk:** high
**Why:** none of this raises an error in the code, but all of it causes review rejection, and every rejection costs a week.
**FIND:**
- Permission strings: is every declared permission actually used, have unused ones been removed, do the strings explain why the permission is needed.
- Data disclosure (App Store privacy questionnaire, Google Play Data Safety) matching what is really collected. For iOS, the privacy manifest (`PrivacyInfo.xcprivacy`) and the required-reason API declarations.
- **In-app account deletion** present and discoverable (mandatory on the App Store).
- Privacy policy and terms URLs resolving.
- If there is in-app purchase: do the product ids match the store exactly, are the agreements signed, is there a restore button, are subscription terms and price shown on screen.
- Age rating, screenshots and description current. Demo account supplied in the review notes.
**FIX:** close every gap and remove unused permissions.
**VERIFY:** read the warning list in the store console before submitting; it should be empty. Do one cold start from TestFlight or the internal test track.

### M6.2 Purchases and entitlement
**Risk:** critical
**Why:** if entitlement is decided on the client, free access is one line of edit away. If sandbox acceptance is left on, a test purchase opens a real subscription.
**FIND:** where entitlement comes from: a receipt verified on the server, or a field sent by the client. Is receipt verification done server-side with the signature chain checked. Is sandbox or test-purchase acceptance enabled in production. Does access open when a payment fails. Is the simulation path development-only.
**FIX:** entitlement comes only from a verified receipt. Turn off sandbox acceptance before release. Ignore any subscription field sent by the client.
**VERIFY:** send a subscription field from the client; it must not be written. Send an unsigned receipt; it must be rejected. The production configuration must print no sandbox warning.

### M6.3 Versioning and the OTA rule `[F]`
**Risk:** critical
**Why:** an over-the-air update only changes JS. If the new JS calls a native module the user's build does not contain, the app crashes on launch. That hits the entire user base at once.
**FIND:** were any native modules added or native configuration changed in this round. Have the version and build numbers been raised. What is the runtime version policy and does it line up with the version. Is the update channel correct.
**FIX:** **if a native module or native configuration changed, the version number must be raised and a new build shipped; it does not go out over the air.** If only JS changed, an OTA update is sufficient.
**VERIFY:** apply the update to the previous release's build and cold start it. It must not crash. This test is not skippable.

### M6.4 Device and OS matrix
**Risk:** medium
**Why:** the smallest screen and the oldest supported OS are the two configurations development never opens.
**FIND:** what the minimum supported OS version is and whether it was actually tested. Does the layout break on the smallest and largest screens. Are notch and home-indicator safe areas correct on every screen. Does text overflow at the largest system font size. If dark mode is supported, was it checked in both. What does a first launch with no connection show.
**FIX:** fix the layout and compatibility issues found.
**VERIFY:** walk the main flows on at least three device profiles (small phone, large phone, tablet if supported) and capture screenshots.
