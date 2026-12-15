PRÉPA A2 — INSTALLABLE APP VERSION
==================================

Phones only let you "Add to Home Screen" for a website (https), not for a file.
This folder is the website version. Put it online once (free), then anyone can
open the link and install it like an app. After the first visit it works offline.

What's in the folder
--------------------
index.html             the app (same as the file you already have)
manifest.webmanifest   app name, colours and icon, so phones can install it
sw.js                  makes it work offline after the first visit
icons/                 the home-screen icon

Put it online with GitHub Pages (free, about 5 minutes)
--------------------------------------------------------
1. Go to github.com and sign in (or create a free account).
2. Click "New repository". Name it, for example: prepa-a2. Choose Public. Create it.
3. On the new repository page, click "uploading an existing file".
4. Unzip prepa-a2-app.zip, open the folder, select EVERYTHING inside it
   (index.html, manifest.webmanifest, sw.js and the icons folder) and drag it in.
   Click "Commit changes".
5. Go to Settings > Pages. Under "Branch", choose "main" and "/ (root)", then Save.
6. Wait 1–2 minutes. Your link is:  https://YOUR-USERNAME.github.io/prepa-a2/

Install it on a phone
---------------------
Android (Chrome):  open the link > tap the ⋮ menu > "Install app" or "Add to Home screen".
iPhone (Safari):   open the link > tap Share > "Add to Home Screen".
Laptop (Chrome/Edge): open the link > click the install icon in the address bar.

Updating later
--------------
Upload the new index.html over the old one, and in sw.js change
const V='prepa-a2-1'  to  const V='prepa-a2-2'  (then -3, -4…) so phones download the update.

Good to know
------------
- Progress is saved on each phone, inside the installed app.
  To move it, use Profile > "Copy my progress code".
- Anyone you send the link to can install it too.
