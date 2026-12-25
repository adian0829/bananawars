# Banana Wars: Plantation Front: website, support, privacy and press kit

This folder is the complete website. It is plain HTML and CSS, so there is nothing to build or install. It has no cookies, no trackers, no external fonts and no scripts.

| Page | English | Español | 简体中文 | Русский |
|---|---|---|---|---|
| Home (marketing) | `index.html` | `es/index.html` | `zh/index.html` | `ru/index.html` |
| Support | `support.html` | `es/support.html` | `zh/support.html` | `ru/support.html` |
| Privacy policy | `privacy.html` | `es/privacy.html` | `zh/privacy.html` | `ru/privacy.html` |
| Press kit | `presskit/index.html` (English, with descriptions in all four languages) | | | |

Other files: `style.css` (the whole look), `img/` (web images), `presskit/screenshots/` and `presskit/images/` (full-size downloads), `404.html` (the "page not found" page), and `.nojekyll` (tells GitHub to publish the files exactly as they are).

---

## Step 1: Your details (done)

The support address (bananawarsgame@gmail.com) and the developer name (Aaron Diangikes) are already filled in on every page.

The privacy policy is dated **25 December 2026**. If you change it later, change the date at the top of all four privacy pages.

## Step 2: Make the repository

1. In Safari, go to **github.com** and sign in. Make a free account if you don't have one.
2. Tap the **+** at the top right (or your profile picture menu), then **New repository**.
3. Repository name: **`bananawars`**. Use exactly this name: the "page not found" page and the URLs below assume it. Choose **Public**. Leave "Add a README" unticked. Tap **Create repository**.

Tip: if a button described here is missing on the phone, open Safari's **aA** menu and choose **Request Desktop Website**. GitHub then shows the full page.

## Step 3: Upload the files from the iPhone

Get the folder onto the iPhone first (for example, save `bananawars-site.zip` to the Files app and tap it once: Files unzips it into a folder).

GitHub's upload page puts files into whichever folder you are in, and iPhone can upload files but not whole folders. So upload one folder at a time:

1. **Main folder.** On the new repository's page, tap **uploading an existing file** (or **Add file › Upload files**). Tap **choose your files**, open the unzipped folder in Files, select `index.html`, `support.html`, `privacy.html`, `404.html`, `style.css`, `app-ads.txt` and `README.md`, and tap **Open**. Tap **Commit changes**.
2. **Make each sub-folder.** GitHub makes a folder when you create a file inside it. For each folder below, tap **Add file › Create new file**, type the name exactly as shown (the `/` creates the folder), leave the content empty or type `-`, and tap **Commit changes**:
   - `img/.keep`
   - `es/.keep`
   - `zh/.keep`
   - `ru/.keep`
   - `presskit/screenshots/.keep`
   - `presskit/images/.keep`
3. **Fill each sub-folder.** Tap into the folder on GitHub (for example `img`), then **Add file › Upload files**, select **all** the files from the same folder in Files, and **Commit changes**. Do this for:
   - `img` (20 files)
   - `es`, `zh`, `ru` (3 files each: `index.html`, `support.html`, `privacy.html`)
   - `presskit` (1 file: `index.html`)
   - `presskit/screenshots` (8 files)
   - `presskit/images` (2 files)
4. **Add `.nojekyll`.** Back at the top of the repository, tap **Add file › Create new file**, name it `.nojekyll`, leave it empty (or type `-`), and **Commit changes**. iPhone's Files app hides files whose name starts with a dot, which is why you make this one by hand.

Check the result: the repository should show `404.html`, `README.md`, `app-ads.txt`, `index.html`, `privacy.html`, `style.css`, `support.html`, `.nojekyll` and the folders `es`, `img`, `presskit`, `ru`, `zh`.

(With a computer, or if Claude pushes it for you, it's simpler: put the folder's contents in the repository and push. In that case the `.keep` files are not needed.)

## Step 4: Turn on GitHub Pages

1. In the repository, tap **Settings** (in desktop view it's the last tab along the top).
2. In the left menu, tap **Pages**.
3. Under **Build and deployment**: Source **Deploy from a branch**; Branch **main**, folder **/ (root)**. Tap **Save**.
4. Wait one or two minutes and reload. The top of the page then says **"Your site is live at https://YOUR-GITHUB-NAME.github.io/bananawars/"**.
5. Open the home, support and privacy pages in Safari and check that they load, that the pictures show, and that the language switcher (EN · ES · 中文 · RU at the top) works.

`YOUR-GITHUB-NAME` below means your GitHub user name, in lower case.

## Step 5: The URLs for App Store Connect

| App Store Connect field | Where it is | URL to paste |
|---|---|---|
| **Support URL** (required) | version page, per language | `https://YOUR-GITHUB-NAME.github.io/bananawars/support.html` |
| **Marketing URL** (optional) | version page, per language | `https://YOUR-GITHUB-NAME.github.io/bananawars/` |
| **Privacy Policy URL** (required) | App Information (per language) | `https://YOUR-GITHUB-NAME.github.io/bananawars/privacy.html` |

App Store Connect lets you set these separately for each language of the listing. Use the matching pages:

| Language in App Store Connect | Support URL | Marketing URL | Privacy Policy URL |
|---|---|---|---|
| English (U.S.) | `…/bananawars/support.html` | `…/bananawars/` | `…/bananawars/privacy.html` |
| Spanish (Mexico) / Spanish (Spain) | `…/bananawars/es/support.html` | `…/bananawars/es/` | `…/bananawars/es/privacy.html` |
| Chinese (Simplified) | `…/bananawars/zh/support.html` | `…/bananawars/zh/` | `…/bananawars/zh/privacy.html` |
| Russian | `…/bananawars/ru/support.html` | `…/bananawars/ru/` | `…/bananawars/ru/privacy.html` |

(`…` stands for `https://YOUR-GITHUB-NAME.github.io`.) If you only fill in English, that's fine: every page has a language switcher.

## Later: when the game is on the App Store

The home page shows a dashed **"Coming soon to the App Store"** button that goes nowhere. When the app is live:

1. In App Store Connect, copy the app's App Store link (App Information › "View on App Store", or the Share button on the store page).
2. Edit `index.html`, `es/index.html`, `zh/index.html` and `ru/index.html`. Each has a comment starting `OWNER:` just above the button. Replace `href="#"` with your link, delete ` is-placeholder` and ` aria-disabled="true"`, and change the button text (suggested text is in the comment).
3. In `presskit/index.html`, change **Release date** from "To be announced", and on the four home pages change the line under the button ("Free, with ads. Release date to be announced.").

## Ads (Google AdMob) and app-ads.txt

The game is free with ads from Google AdMob (about one interstitial after a battle). The privacy policy (§ 5 Advertising) and the support FAQ ("Why are there ads?") describe this.

- `app-ads.txt` holds the AdMob line for publisher ID `pub-3507763882390954`.
- AdMob looks for `app-ads.txt` at the **root of the developer website's domain**. For `https://YOUR-GITHUB-NAME.github.io/bananawars/` that root is `https://YOUR-GITHUB-NAME.github.io/app-ads.txt`, so the file must also go in a second public repository named exactly `YOUR-GITHUB-NAME.github.io` (with GitHub Pages on). Put the developer website URL (the `/bananawars/` home page) in the App Store listing's Marketing URL so that AdMob can find the domain.
- The App Store privacy answers must now list what the AdMob SDK collects (it is no longer "Data Not Collected"). Check them against Google's AdMob guidance before submitting.

## Online 3v3 (relay server)

The privacy policy describes online play (relay server, what is sent, that nothing is kept, Cloudflare as the host) and Game Center invitations. Two things to keep true:

- Keep **Workers Logs** turned off for the relay in the Cloudflare dashboard, and add no Logpush. If logs are ever turned on, the privacy policy and the App Store privacy answers must change.
- If the relay's behavior changes (for example, it starts saving anything), update all four privacy pages and the date before that version is released.

## Notes

- The site has no cookies, analytics or trackers. GitHub, which hosts it, may log visits on its servers as any web host does.
- The armies and companies in the game and on this site are fictional. Real names appear only where they are needed to describe the app: the iPhone, the App Store, iCloud and Game Center, and, in the privacy policy, Apple, Cloudflare (the relay's host) and Google (AdMob, the ad provider), which the policy must name.
- If you name the repository something other than `bananawars`, everything still works except the "page not found" page: edit `404.html` and replace every `/bananawars/` with `/your-repository-name/`.
