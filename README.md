# zexiongc.github.io

Personal academic homepage. The design is adapted from Jon Barron's website.

## Deploy with GitHub Pages
1. On GitHub, create a **public** repository named exactly `zexiongc.github.io`.
2. Upload everything in this folder (`index.html`, `stylesheet.css`, `Zexiong_Chen_CV.pdf`, `images/`, `reports/`, and the hidden `.gitignore`).
   `.gitignore` keeps macOS `.DS_Store` files out of the repo when you push with git. In Finder, press Cmd + Shift + . to show hidden files.
   - On the web: open the repo, click **Add file → Upload files**, drag the files and the `images` folder in, then click **Commit changes**.
   - Or in a terminal:
     ```
     cd website
     git init && git add . && git commit -m "Initial homepage"
     git branch -M main
     git remote add origin https://github.com/zexiongc/zexiongc.github.io.git
     git push -u origin main
     ```
3. Wait 1–2 minutes, then open https://zexiongc.github.io
   If the page doesn't appear, go to **Settings → Pages** and make sure the source is the `main` branch, `/ (root)`.

## Things to replace
- `images/profile.jpg`: headshot, cropped to a square from 9246.HEIC. Replace it with any square photo.
- Optional: swap the paper figures for GIFs from your experiment videos (for example, SPPIRO turning a corner, or the robot hopping). GIFs under about 2 MB load quickly.
- When something happens, add a line at the top of the News list in `index.html`. Items with `class="hidden"` stay folded under "More".
- Each time you update your CV, replace `Zexiong_Chen_CV.pdf` and update "Last updated" in the footer.

To preview locally, just double-click `index.html`.
