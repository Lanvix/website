# Jack Clyde McCullough — Games Portfolio

A static site (plain HTML/CSS/JS, no framework, no Wix). Two things left to do: add your media files, then put it online.

## 1. Add your media

I couldn't pull the video/image files directly (they're hosted on Wix's CDN, which my environment can't reach). Download these 6 files from your existing Wix site and drop them into the `assets/` folder using these exact filenames:

| Save as                    | Source URL |
|-----------------------------|------------|
| `assets/crux.mp4`           | https://video.wixstatic.com/video/3379da_53e3f2ea71ee403ca01f8a8365c11856/480p/mp4/file.mp4 |
| `assets/crux-poster.jpg`    | https://static.wixstatic.com/media/3379da_53e3f2ea71ee403ca01f8a8365c11856f000.jpg |
| `assets/jangos.mp4`         | https://video.wixstatic.com/video/3379da_59973b4fd5c543bc8f8ba6ba076c8d0e/480p/mp4/file.mp4 |
| `assets/jangos-poster.jpg`  | https://static.wixstatic.com/media/3379da_59973b4fd5c543bc8f8ba6ba076c8d0ef000.jpg |
| `assets/skydoria.mp4`       | https://video.wixstatic.com/video/3379da_68031f65c65f4afaa97fb9a37888e072/480p/mp4/file.mp4 |
| `assets/skydoria-poster.jpg`| https://static.wixstatic.com/media/3379da_68031f65c65f4afaa97fb9a37888e072f000.jpg |

Easiest way: open each URL in your browser, right-click the video/image → "Save As", rename it, drop it in `assets/`. Takes a few minutes.

Once that's done, double-click `index.html` to open it locally and check everything plays before you go further.

## 2. Put it online for free — GitHub Pages

You've already got a GitHub account (`Lanvix`), so this costs nothing and gives you a real URL for your CV instead of a wixsite.com link.

**Option A — using the GitHub website (no terminal needed):**
1. Go to github.com and create a new repository, e.g. named `portfolio`. Keep it public.
2. On the repo page, click "Add file" → "Upload files".
3. Drag in `index.html` and the whole `assets/` folder.
4. Commit the upload.
5. Go to Settings → Pages (left sidebar).
6. Under "Source", choose "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
7. After a minute or two, your site is live at:
   `https://lanvix.github.io/portfolio/`

**Option B — using git from your terminal:**
```bash
cd portfolio-site
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/Lanvix/portfolio.git
git push -u origin main
```
Then enable Pages the same way as step 5–6 above.

## 3. Point your CV / LinkedIn at it

Once live, swap the wixsite.com link on your CV and LinkedIn for `https://lanvix.github.io/portfolio/` (or a custom domain later, if you want one — those aren't free, roughly £10–15/year).
