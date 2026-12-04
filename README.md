# 1.  MyBodyLine

MyBodyLine is a native Android fitness journal with Kotlin, XML, Firebase Authentication, SQLite and a companion API for AI Help and venue reminders.

2. Use Android Studio Bumblebee 2021.1
3. Android 12L (API 32), SDK Build-Tools 32.0.0, and Platform-Tools. The project uses Gradle 7.2, Android Gradle Plugin 7.1.3, Kotlin 1.6.10, compile/target SDK 32, and min SDK 26.

## 2. Enable authentication

The launcher has email/password login and Google, Facebook, and phone buttons. Sign in · Create an account opens a separate three-field signup screen. The username field accepts an email address so the same identity works in the email login form. Creating an account signs the user in and opens Home. Returning users with an active Firebase session reopen Home.

1. In Firebase, register Android package `com.mybodyline`. Run `gradlew.bat :app:signingReport` (Windows) or `./gradlew :app:signingReport` and add the debug SHA-1 and SHA-256 fingerprints. Add your release fingerprints before testing a release build.
2. Enable Email/Password, Google, Facebook, and Phone under Authentication → Sign-in method. Set the support email for Google. Google uses the web client ID generated from that configuration.
3. Configure Facebook Login for the Android package and activity `com.mybodyline.ui.MainActivity`, and add the signing key hashes. In Firebase’s Facebook provider configuration, set the Meta App ID and App Secret. Add the Firebase OAuth handler shown there to the allowed redirect URIs in Meta.
5. Configure Firebase’s SMS regions and current SMS billing/quota requirements. For end-to-end testing, use Firebase test numbers and their configured codes. Real users enter an international number and the six-digit code sent by Firebase. The app requests no SMS or contacts permission.

Provider documentation: [Email/password](https://firebase.google.com/docs/auth/android/password-auth), [Google](https://firebase.google.com/docs/auth/android/google-signin), [Facebook](https://firebase.google.com/docs/auth/android/facebook-login), and [Phone](https://firebase.google.com/docs/auth/android/phone-auth). This project uses versions of the Google and Facebook SDKs chosen for the SDK 32 toolchain. Review provider compatibility before a public release.

## 3. Enable AI Help and venue reminders (Reference: Chatgpt)

1. Use Python 3.10+ and copy the variable names in `backend/.env.example` into your hosting platform’s environment settings. Set Firebase Application Default Credentials for the same project used by the Android client. Prefer a managed service identity on a cloud host. For local development set `GOOGLE_APPLICATION_CREDENTIALS` to a private service account file.
2. Set `OPENAI_API_KEY` and `OPENAI_MODEL` to a model available in your OpenAI project that supports the Responses API. Enable **Places API (New)** with billing and set `GOOGLE_PLACES_API_KEY`. Restrict the Places key to that API and your server IPs where possible. Keep server secrets outside the Android project.
3. From `backend/`, install dependencies with `python -m pip install -r requirements.txt`. Start the API with `gunicorn --bind 0.0.0.0:8080 --workers 1 app:app`. Terminate HTTPS at your host or load balancer. Use a shared rate limiter at the gateway before running multiple workers or offering the service publicly.
4. Add the public HTTPS origin to user-level Gradle properties as `myBodyLineApi=https://your-api.example.com`. Rebuild and log in with Firebase. Help uses a built-in guide when the API is absent or unavailable.
5. In **Overcome**, tap **Enable venue reminders**, read the location prompt, and grant precise location. On Android 13+ allow notifications when Android prompts or use **Open notification settings** from Overcome. On a device with a valid fix, the service checks for restaurants and bars within 60 metres. A proximity reminder never records an occurrence. It may fire outdoors or beside a venue. The app uses foreground location only.

Both endpoints require a Firebase ID token in `Authorization: Bearer <token>`.

| Endpoint | JSON request | JSON response |
| --- | --- | --- |
| `POST /v1/help` | `{"routine":"Yoga","question":"How do I begin?"}` | `{"answer":"…"}` |
| `POST /v1/nearby` | `{"latitude":12.97,"longitude":77.59}` | `{"place":"a restaurant or bar"}`, or an empty place |

The journal stays in SQLite on the current device, scoped to the signed-in account. Help sends the selected routine and question to the wellness service. Nearby search sends the current location and keeps no location history in the project database. Review your hosting and provider telemetry and Google Maps attribution terms for your deployment. The app includes general wellness guidance and two built-in illustrations, for chair sit-to-stand and mountain pose. Illustrations are the same for their routine regardless of the AI answer.

References: [Nearby Search](https://developers.google.com/maps/documentation/places/web-service/nearby-search), [Places policies](https://developers.google.com/maps/documentation/places/web-service/policies), [Responses API](https://platform.openai.com/docs/api-reference/responses), and [notification permission behavior](https://developer.android.com/develop/ui/views/notifications/notification-permission).

## 4. Use the tracker

| Screen | Behavior |
| Home | Nine routines, a seven-day graph per routine, separate graphs for alcohol, smoking and junk food, and routine detail with actionable tasks and a logging form. |
| Activities | Today’s totals appear on Home. Activities shows the dated entries behind them, allows previous/next day browsing, and can remove manual entries. The selected current day rolls forward at local midnight. |
| Help | Choose a routine and enter a question. Returns built-in tips in demo mode or a live answer when the API is available. Exercise and Yoga include reference images. | **Currently API is not available**
| Profile | My account, Activities, Help, Share via the Android share sheet, and Log out. The share message contains the app name and description.
Logging uses a structured activity picker, an amount, and an optional free-text note. A mismatched activity is rejected before writing to the graph. Notes are kept as entered and are not analyzed. Fats and Overcome support zero check-ins. An absent entry shows as a dash. Charts show totals in the routine’s own units. Lower values are only presented as a goal where the user chooses to reduce a tracked item. Nutrition logs servings and Diet logs planned meals.

On **Footsteps**, choose **Enable phone step tracking**. Android 10+ requests Activity Recognition. The app uses the hardware step detector, with step counter fallback. It counts while open, uses sensor event timestamps to assign days, and does not estimate steps from GPS distance or vehicle motion. On counter-only devices the first reading establishes a baseline. Users can manually record missing steps, ideally avoiding duplication with an existing sensor total.
near a known venue. Confirm a reminder does not create a journal entry.
- Help: try the two movement illustrations, an API response, and built-in fallback with the service offline.
