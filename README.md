# StampReport (working name)

GPS stamp camera that turns job photos into a PDF report. Three screens: Camera, Jobs, Report.
Works offline. No accounts, no server.

**Important:** this code was written without being compiled or run on a phone. Expect the first
build to possibly stop on an error. If it does, open the failed run on the Actions tab, copy the
red error text and paste it back to Claude (or your developer); such errors are usually a one-line fix.

Use a computer for the steps below (a phone browser makes them hard).

---

## 1. Change two things first

| What | File | What to change |
|---|---|---|
| App name | `app/src/main/res/values/strings.xml` | the `app_name` line near the top |
| App ID | `app/build.gradle.kts` | the `applicationId` line, e.g. `com.yourname.yourapp` |

The **App ID can never be changed** after your first upload to Google Play, so choose it now.
Lowercase letters, digits and dots only.

## 2. Build with GitHub Actions (nothing to install)

1. Create a free account at github.com.
2. Press **+** (top right) > **New repository**. Give it a name, choose **Private**, press **Create repository**.
3. On the new page press **uploading an existing file**.
4. Unzip the project on your computer. Open the folder, select **everything inside it** and drag it
   into the browser page. Press **Commit changes**.
   - The folder `.github` must be included. On a Mac it is hidden: press `Cmd + Shift + .` in Finder to show it.
5. Open the **Actions** tab. A run called **Build app** starts by itself (about 5 to 10 minutes).
   - If the Actions tab shows no run: the `.github` folder was not uploaded. Press **Add file > Create new file**,
     type the name `.github/workflows/build.yml`, paste the contents of that file from the zip, and commit.
     Do the same for `.github/workflows/make-keystore.yml`.
6. When the run shows a green tick, open it and scroll down to **Artifacts**:
   - `test-apk`: the test app for your own phone.
   - `release-aab`: the file for Google Play (only usable after step 4 below).

To build again later: change any file on GitHub, or Actions > Build app > **Run workflow**.

## 3. Try it on your phone

1. Download `test-apk`, unzip it, and send the `.apk` file to your phone (WhatsApp to yourself, Drive, cable).
2. Open it on the phone and allow "install unknown apps" when asked.
3. Check: take a photo, look at it in the gallery (album named after the job), make a PDF, share it.

To try Pro features (logo, unlimited reports) in the test APK, open Settings and switch on
"Try Pro features (test build only)". That switch does not exist in the Google Play version.

The test version shows Google's test ad on the Projects screen. Buying Pro only works in a version
installed from Google Play (see step 6).

## 4. Sign the app for Google Play (once)

Google Play only accepts a signed file. The signing key is created for you on GitHub.

1. In your repository: **Settings > Secrets and variables > Actions > New repository secret**.
   Name: `KEYSTORE_PASSWORD`. Value: a password you invent (6+ characters). Write it down.
2. **Actions > Create signing key (run once) > Run workflow**.
3. When it is green, open the run and download the artifact `signing-key`. Unzip it. It holds two files:
   - `upload-keystore.jks`: your key. **Keep a safe copy** (email it to yourself, cloud drive). Never share it.
   - `keystore-base64.txt`: the same key as text.
4. Add a second secret. Name: `KEYSTORE_BASE64`. Value: open `keystore-base64.txt`, copy all of it, paste.
5. **Actions > Build app > Run workflow**. The `release-aab` from this run is signed and ready for Google Play.

Do not run "Create signing key" again later. If Google Play ever rejects an update because of the key,
you used a different key than the first time.

Each build gets a higher version number automatically, which Google Play requires for every upload.

## 5. Put in your real ad IDs

The project ships with Google's public **test** ad IDs. Publishing with test IDs earns nothing;
clicking your own real ads gets an AdMob account banned, so keep test IDs while testing.

1. Create an account at admob.google.com. Add an app (Android). Create one **Banner** ad unit.
2. Open `app/src/main/res/values/ids.xml` and replace:
   - `admob_app_id` with your App ID (it contains a `~`)
   - `admob_banner_id` with your banner ad unit ID (it contains a `/`)
3. In AdMob, under **Privacy & messaging**, create a "European regulations" message. The app already shows it when required.
4. Build again.

## 5b. Map picture on the stamp

Out of the box the small map on the photo comes from **OpenStreetMap**, which needs no key and costs nothing.
Before publishing, read the OpenStreetMap tile usage policy: its free servers are for light use, and an app
with many users should switch to a paid tile provider or to Google.

To use a **Google** map instead:

1. Go to console.cloud.google.com, create a project, and add a billing account (Google requires one;
   check the current free allowance and prices for "Maps Static API").
2. **APIs & Services > Library**: enable **Maps Static API**.
3. **APIs & Services > Credentials > Create credentials > API key**. Restrict the key to "Maps Static API".
4. Paste the key into `app/src/main/res/values/ids.xml`, in the `google_maps_key` line, and build again.

Each new spot where a photo is taken downloads one small map. Read the map provider's terms on saving
map images before you publish.

## 6. Set up the Pro purchase

1. In Play Console, after your first upload: **Monetize > Products > One-time products > Create**.
2. Product ID: `pro_unlock` (must match `billing_pro_product_id` in `ids.xml`). Set a name and a price. Activate it.
3. To test buying without paying: **Play Console > Settings > License testing**, add your Gmail address.
4. Purchases only work in a build installed from Google Play (internal or closed testing), not the test APK.

## 7. Google Play checklist

- Developer account (US$25, one time).
- A new personal account must run a **closed test with at least 12 testers for 14 days** before going public.
- **Privacy policy URL**: publish `PRIVACY_POLICY.md` somewhere public (a free Google Sites page works)
  after filling in your name, email and date.
- **Data safety form**: declare that the app uses location and photos on the device only, and that the
  free version contains Google AdMob (which collects device identifiers and usage data for advertising).
  Answer **Yes** to "Does your app use an advertising ID?".
- **Ads**: answer "Yes, my app contains ads".
- Store listing: icon 512x512, feature graphic 1024x500, at least 2 phone screenshots.

## 8. Building with Android Studio instead (optional)

1. Install Android Studio (free), choose **Open**, and select the project folder.
2. Wait for "Gradle sync" to finish. Accept any offer to install missing SDK parts.
3. Connect your phone by cable and press the green **Run** button.
4. For Google Play: **Build > Generate Signed App Bundle**, and follow the wizard.

## Where things are

| Folder / file | What it is |
|---|---|
| `app/src/main/res/values/strings.xml` | Every piece of text in the app (copy this file to translate) |
| `app/src/main/res/values/ids.xml` | Ad IDs and the Pro product ID |
| `app/src/main/java/app/stampreport/ui/` | The three screens and the settings sheet |
| `app/src/main/java/app/stampreport/camera/` | Location, stamp drawing, saving photos |
| `app/src/main/java/app/stampreport/pdf/` | The PDF report |
| `app/src/main/java/app/stampreport/billing/` | The one-time Pro purchase |
| `app/src/main/java/app/stampreport/data/` | Jobs and photos list, settings |
| `PRIVACY_POLICY.md` | Privacy policy draft |

## How the free limit works

Free: 3 PDF reports per calendar month, one banner on the Jobs list.
Pro: unlimited reports, logo on stamp and report, no ads.
The count is kept on the phone. Change the number in `data/Prefs.kt` (`FREE_REPORTS_PER_MONTH`).
