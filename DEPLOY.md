# Deploy the interactive studio

1. Keep `README.md` and the root `assets/` folder in your `Belise-MS` repository.
2. Copy the contents of `site/` into a folder named `docs/` at the repository root (so `docs/index.html` and `docs/assets/` exist).
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/docs`, then Save.
6. Your interactive studio should be published at:
   `https://Belise-MS.github.io/Belise-MS/`

Before publishing, update project URLs in `docs/index.html` if your actual repository names differ. The six links are currently placeholders. The terminal supports: `help`, `whoami`, `projects`, `stack`, `contact`, `clear`. The Skills Universe displays eight core skills directly, with the wider skill areas still available through the terminal `stack` command.

GitHub profile READMEs cannot run JavaScript. The interactive terminal therefore lives on GitHub Pages, while the profile README links to it. The README project cards are clickable image links.
