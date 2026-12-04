# A birthday surprise for Lina

A colourful, mobile-first birthday website in English, with a gift reveal, confetti and an interactive painting canvas.

## Publish on GitHub Pages

1. Create a GitHub repository and upload the contents of this folder. Keep `index.html` in the repository root, alongside `style.css`, `app.js`, `.nojekyll` and the `assets` folder.
2. Open **Settings > Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select **main** and **/(root)**, then save.
5. Once deployment finishes, GitHub shows the website URL in the Pages settings.

No installation or build command is needed. All website assets are local, and relative paths support GitHub Pages project URLs.

Official instructions: [Configure a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Preview locally

Open `index.html` in your browser. For clipboard support, use a local HTTP server or the published HTTPS website. If clipboard access is unavailable, the site selects the gift code for manual copying.

## Files

- `index.html`: content, greeting, workshop details and certificate links.
- `style.css`: responsive layout and visual design.
- `app.js`: gift reveal, confetti, clipboard and painting controls.
- `assets/`: images, fonts and the original gift certificate.
- `.nojekyll`: serves the static website without Jekyll processing.

## Gift certificate and visibility

The website includes the real redeemable gift code in `index.html` and the original certificate at `assets/lina-gift-certificate.pdf`. Publishing these files makes them accessible to website visitors; a public repository also exposes its source. A collapsed certificate section does not protect the code. Remove the code and PDF before publication if you prefer to deliver the certificate privately.

## Credits

The decorative painted-glass still life was generated for this website. The illustrative workshop photograph comes from the supplied gift certificate. Fraunces fonts are distributed under the SIL Open Font License: [Fraunces project](https://github.com/undercasetype/Fraunces).
