# How to put your gacha online (plain-language guide)

You don't need to know any code or terminal commands. We'll do everything in your web browser.

---

## What you'll get at the end

A free public website like:
**https://your-username.github.io/your-repo-name/**

Anyone with the link can play the gacha.

---

## Before you start — clean up the folder

Open `C:\Users\RAIDER GE76\Documents\Claude\Projects\Toys and Art\` in File Explorer. **Delete these scratch files** so they don't end up online (right-click → Delete):

- `_probe.txt`
- `_size_probe.txt`
- `_size_probe2.txt`
- `_mov-preview.jpg`
- `logo-render.png`
- `preview-card-mockup.png`
- `preview-immersive.png`
- `preview-with-mascot.png`
- `preview-final.png`

These were just scratch images. The gacha doesn't use them.

---

## Step 1 — Open your repo

1. Go to **github.com** and log in.
2. Click into the repo you already created. You should land on a page that shows your repo name at the top and either an empty file list or a default README.

---

## Step 2 — Upload the files

1. Look for the **"Add file"** button near the top right of the file list. Click it.
2. Choose **"Upload files"** from the dropdown.
3. Open the `Toys and Art` folder in File Explorer.
4. **Select everything** (Ctrl + A) and **drag it onto the GitHub upload page**. You'll see all the file names appear in a list.
   - The `images/dioramas/` and `videos/` subfolders need to come along. GitHub's drag-and-drop handles folders fine — just include them in the selection.
5. Scroll down. In the box that says **"Commit changes"**, type something like:
   - **Commit message:** `Initial upload`
6. Make sure **"Commit directly to the main branch"** is selected.
7. Click the green **"Commit changes"** button.

GitHub will spin for 30 seconds to a few minutes uploading everything (~11 MB total). When it's done, you're back on the file list and your files are all there.

---

## Step 3 — Turn on GitHub Pages

1. In the repo, click the **"Settings"** tab (top of the page, far right).
2. In the left sidebar, click **"Pages"** (under the "Code and automation" section).
3. Under **"Build and deployment"** you'll see a section called **"Source"**.
   - Set the dropdown to **"Deploy from a branch"**.
4. Below that, **"Branch"** appears.
   - Set the first dropdown to **`main`**.
   - Set the second dropdown to **`/ (root)`**.
   - Click **"Save"**.
5. A yellow banner appears: *"Your GitHub Pages site is currently being built…"*
6. **Wait 1–2 minutes.** Refresh the page.
7. The banner turns green and shows your live link:
   - *"Your site is live at https://your-username.github.io/your-repo-name/"*

**Click that link.** Your gacha should load.

---

## If something looks wrong

**The gacha loads but the mascot isn't moving / I see a broken image:**
Hard refresh the page once with **Ctrl + F5**. GitHub Pages sometimes serves an old cached version for a minute.

**I see a 404 "Page not found":**
GitHub Pages can take up to 10 minutes the very first time. Wait, then refresh.

**The diorama pictures don't appear, only emoji:**
The `images/dioramas/` folder didn't upload. Go back to your repo, click into `images/`, and check that the `dioramas` folder is there with 51 PNGs inside. If not, repeat Step 2 and make sure to include subfolders.

**The mascot video isn't playing:**
Click into `videos/` in your repo and confirm `mascot.webm` is there. Some old browsers (Safari 14 and earlier, IE) can't play VP9 alpha video — try Chrome, Edge, or Firefox.

---

## Updating the gacha later

Anytime you want to change items, swap a logo, etc.:

1. Edit the file on your computer (e.g. open `index.html` in Notepad or VS Code).
2. Go to your repo on github.com.
3. Click into the file you changed.
4. Click the pencil icon (✏️ "Edit this file").
5. Paste the new content. Scroll down, click "Commit changes".
6. Wait ~1 minute. Your live site updates automatically.

Or, easier for replacing whole files:
1. Go to your repo's main page.
2. Click "Add file" → "Upload files".
3. Drag the changed file in. It will overwrite the old one.
4. Commit.

---

## Sharing with people

Once Pages is on, the URL is **permanent and shareable**:
- Put it on a poster: a QR code linking to that URL works great on event signage.
- Share in chat: just paste the link.
- Phones, tablets, laptops all work.

That's it. No server, no logins, no costs.
