Broodmind drill - phone app

Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png
Upload all six to the same folder of any HTTPS host. GitHub Pages is free:

1. On github.com, create a new public repository, for example broodmind-drill.
   Use its own repository. Don't put it in a folder inside your catalyst-drill repository:
   the Catalyst app would handle its pages and mix up the two apps' offline copies.
2. Add file > Upload files. Select all six files and commit.
3. Settings > Pages > Source: Deploy from a branch, branch main, folder / (root). Save.
4. After a minute or two the app is at https://YOUR-NAME.github.io/broodmind-drill/
5. Open that address in Chrome on your phone. Menu > Install app (or Add to Home screen > Install).
   On an iPhone: Safari > Share > Add to Home Screen.

Progress (XP, rank, streaks, accuracy, weak spots, game history, roster) is saved on the phone.
Use Progress > Copy backup now and then.
Moving progress from the Claude version: open it in Claude, go to Progress > Copy backup,
then in the phone app paste the code into the Backup box and tap Restore.
Updating: upload a new index.html to the repository. The app picks it up the next time it opens online.
