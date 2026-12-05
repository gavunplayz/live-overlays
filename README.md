# GP48 Live Counters

A transparent OBS browser overlay for the YouTube subscriber count on `@GP48YT` and the Twitch follower count on `gavunplayz`.

## Files

- `index.html` — transparent overlay for OBS.
- `counts.json` — latest published counts, refreshed by GitHub Actions.
- `update_counts.py` — fetches counts from YouTube and Twitch.
- `.github/workflows/update-counts.yml` — refreshes the data every five minutes and can also be run manually.

## One-time setup

### 1. Create API credentials

**YouTube**
1. Open the Google Cloud Console and create/select a project.
2. Enable **YouTube Data API v3**.
3. Create an API key. Restrict it to YouTube Data API v3 where possible.
4. Add the key to this repository as the Actions secret `YOUTUBE_API_KEY`.

**Twitch**
1. Open the Twitch Developer Console and register an application.
2. Copy its Client ID and generate a Client Secret.
3. Add these repository Actions secrets:
   - `TWITCH_CLIENT_ID`
   - `TWITCH_CLIENT_SECRET`

Never put API secrets in `index.html`, `update_counts.py`, or any other public file.

### 2. Add GitHub Actions secrets

In the repository, open **Settings → Secrets and variables → Actions → New repository secret** and add the three names above exactly.

### 3. Enable GitHub Pages

Open **Settings → Pages** and set the build source to **Deploy from a branch**, branch **main**, folder **/(root)**. Save.

The overlay URL should then be:

`https://gavunplayz.github.io/live-overlays/`

### 4. Run the first update

Open **Actions → Update social counters → Run workflow**. Check the run logs. A successful run updates `counts.json`. Scheduled updates run every five minutes, although GitHub may delay scheduled jobs during busy periods.

If the Twitch API rejects the app access token for the follower-count endpoint, the workflow will show the API error in its logs; the Twitch authorization method will need to be adjusted before that counter can update.

## OBS setup

1. Add a **Browser Source** in OBS.
2. Set its URL to the overlay URL above.
3. Set a canvas-friendly width and height (for example, 600 × 260).
4. Keep the background transparent.

Optional URL parameters:
- `?youtube=0` hides the YouTube counter.
- `?twitch=0` hides the Twitch counter.
- `?youtube=0&twitch=1` shows Twitch only.

The page checks for newly published count data every 30 seconds. The official API data itself is refreshed by the scheduled GitHub Action, so changes are not instantaneous. YouTube may round subscriber totals to three significant figures.


## Route overlay

Two additional GitHub Pages routes are included:

- Display overlay: `https://gavunplayz.github.io/live-overlays/route.html`
- Manager: `https://gavunplayz.github.io/live-overlays/routemanage.html`

The manager uses Firebase Email/Password Authentication. The route display reads live data from Firebase Realtime Database at `routeOverlay`. Optional route logo images are uploaded to Firebase Storage; their download URL is saved with the route data.

### Firebase setup for routes

The supplied Firebase web configuration is included in both route pages. The route pages also use the project's default Realtime Database URL: `https://rps-battle-royale-5cdb9-default-rtdb.firebaseio.com`. If your Realtime Database console shows a different URL, update the `databaseURL` value in both `route.html` and `routemanage.html`.

1. In Firebase Console, create/enable **Realtime Database** for this project.
2. In **Authentication → Sign-in method**, enable **Email/Password**, then create an account for the route manager under **Authentication → Users**.
3. In Realtime Database → Rules, publish the contents of `firebase-database.rules.json`. This makes the overlay data publicly readable while requiring a signed-in Firebase user to edit it.
4. In **Storage**, create/enable the bucket shown in the supplied Firebase config.
5. In Storage → Rules, publish the contents of `firebase-storage.rules`. This allows public reads for the overlay logo and requires sign-in for uploads/deletes.
6. Open the manager URL, sign in with the Firebase account, edit the route, and select **Save route changes**. The OBS page updates live.

**Access note:** the current rules allow any account authenticated in this Firebase project to edit the route or upload/delete route assets. Only create accounts for people you trust. For tighter access, replace the broad signed-in rule with an allowlist of your manager's Firebase Auth UID.

### OBS

Add a Browser Source with `https://gavunplayz.github.io/live-overlays/route.html`. The page has a transparent outer background; set the browser source dimensions to fit your stream layout.
