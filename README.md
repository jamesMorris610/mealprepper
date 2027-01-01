# Meal Prep Helper

A single-page meal planner: calorie log, weekly plan, recipe book, store cupboard and shopping list.

## Put it on GitHub Pages (free)

1. On github.com choose **New repository**. Name it `meal-prep-helper`, set it to **Public**, and create it.
   (The app's code has no personal data in it. Your meals and logins live in a separate **private** repo the app creates itself.)
2. On the new repo's page choose **uploading an existing file** and drag in every file from this folder
   (`index.html`, `sw.js`, `manifest.webmanifest`, the three icons, this README). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* pick **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
4. After a minute the page shows your address: `https://YOUR-USERNAME.github.io/meal-prep-helper/`.
5. Open that address in Safari on each iPhone, tap **Share → Add to Home Screen**.

## Updating

Upload a new `index.html` over the old one. Phones pick it up the next time they open the app with a connection.

## Sync

In the app: **Me → Account & sync**. On the first device paste a GitHub token once (classic, with the `repo` and `workflow`
boxes ticked) and create your account. On every other device use **Scan a setup code** instead — no token to type.

## Notifications

**Me → Notifications → Turn on notifications on this device**, on each phone or computer that should get them.
On an iPhone the app must be opened from its Home Screen icon (Safari → Share → Add to Home Screen), on iOS 16.4 or later.
The app installs a small script in your private `mealprep-helper-data` repo; GitHub runs it to send each notification.
