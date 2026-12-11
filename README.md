# The Everyday Edit — iPhone PWA starter

## What's included
- `index.html`: responsive app with an all-category Overview plus My Day, My Home, Dinner, Family, My Budget and Just Me.
- The Overview is now named **The Daily Quest**. It shows a 10-task daily challenge, a progress bar, points earned (10 per completed task), and 10 bonus points for every task completed beyond the first 10. It includes checkable priorities, household tasks, family reminders, self-care tasks, and custom tasks from the other sections.
- My Day supports dated custom tasks with completion and remove controls. Daily checklist items reset for the new day; existing saved data is preserved on the first upgrade.
- Dinner includes a weekly dinner picker, 22 built-in meal ideas, custom meals, recipe details with ingredients and step-by-step instructions, make-ahead/storage notes, and grocery-list integration.
- `manifest.webmanifest`: installable web-app metadata.
- `sw.js`: basic offline cache.
- `icon-192.png` and `icon-512.png`: app icons.

## Publish free with GitHub Pages
1. On a computer, sign in to GitHub and create a **public** repository named `everyday-edit`.
2. Choose **Add file → Upload files** and upload every file in this folder (including `.nojekyll` if present).
3. Commit the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The site address will be shown in Settings → Pages, usually `https://YOUR-USERNAME.github.io/everyday-edit/`.
7. Open that address in **Safari on your iPhone**. Tap Share → Add to Home Screen. Enable **Open as Web App** if shown, then tap Add.

GitHub Pages sites are public. Do not put private financial information, names, account numbers, or personal documents into the repository. The app's entered data is stored locally in the browser on the phone; it is not uploaded to GitHub.

## Data and backups
Use the in-app **Export backup** button regularly. It downloads a JSON backup. Store it somewhere safe. **Import backup** restores a previous export and replaces current app data.

## Important limitations of this first version
- No bank connection, cloud sync, password protection, or automatic backup.
- Local browser storage can be lost if website data is cleared or the device is replaced.
- The Dinner section starts with an editable recipe library of 22 family meals, and supports custom recipes. Choose a recipe for each day, open any recipe for ingredients and instructions, and add ingredients from the selected weekly menu to the grocery list.
- Offline availability begins after the app has been opened online and its files have been cached.

## My Home task controls
- Add custom home tasks to Daily quick tidy, Thursday weekly reset, or Friday shopping & prep.
- Edit, remove, or move any home task to tomorrow.
- Existing built-in home tasks and their saved completion state are preserved during the upgrade.


## The Home Refresh
- Added a room-by-room deep-clean checklist for the kitchen, living and dining room, both bedrooms, two upstairs bathrooms, downstairs half bath, and laundry area.
- Deep-clean checkmarks and progress are saved locally in the existing app data.
- Removed the visible Remove button from My Home task rows to reduce clutter. Existing edit and move-to-tomorrow controls remain.
