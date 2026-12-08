# Iron Ranger

A free, private workout tracker that runs in your phone's browser and installs to your home screen like an app.

- Rotating workout plans (muscle-group split or full body)
- Sets, reps and weight logging with "last time" notes
- Exercise swaps filtered by the equipment at your gym
- Shuffle workouts, personal bests, milestone badges, timestamped exercise notes
- Works offline. All data stays on your phone and is never uploaded anywhere.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colors and icon for the home screen |
| `sw.js` | Offline support |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon.svg` | App icons |

## Put it on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it `iron-ranger`, set it to **Public** (free GitHub Pages needs a public repo), and click **Create repository**.
2. On the new repo's page, click **uploading an existing file**. Drag in all the files from this folder (not the folder itself), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, the branch to **main**, and the folder to **/ (root)**. Click **Save**.
4. Wait a minute or two, then refresh the Pages settings page. Your link appears at the top: `https://YOUR-USERNAME.github.io/iron-ranger/`

The code is public, but your workout data never is. It lives only on your phone.

## Install it on your iPhone

1. Open your link in **Safari** (it has to be Safari).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. From now on, always open Iron Ranger from the home-screen icon. It opens full-screen and works without signal.

**Note:** the home-screen app keeps its own data, separate from Safari. If you logged anything in Safari or in the Claude version first, go to **Gym → Copy backup** there, then open the home-screen app and paste it under **Gym → Restore from backup**.

## Keep your data safe

- Tap **Gym → Copy backup** every week or two and paste it somewhere private, like a note on your phone.
- Deleting the home-screen icon deletes its data, so take a backup first.
- Turn on two-factor login for your GitHub account, so nobody else can change the app's code.

## Updating the app later

1. Upload the new `index.html` to the repo (it replaces the old one).
2. Open `sw.js`, change `iron-ranger-v1` to `iron-ranger-v2` (v3 the next time, and so on), and commit the change.
3. Open the app twice. The first time it downloads the update, and the second time it uses it.

Your logged data is not affected by updates.

## Sharing with friends

Send them your link. Each person who adds it to their home screen gets their own private copy, and nobody can see anyone else's data. To share a routine, open it in **Plan → Edit → Share** and send the code. They paste it under **Plan → Import a friend's workout**.
