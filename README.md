# Noir & Light — GitHub-only edition

No external backend or dependencies. Public pages are static HTML; the studio commits gallery metadata and compressed images using the GitHub Contents API.

## Install
1. Back up your repository. Extract this archive and commit its contents at the root of b13-testing/photo_website on main. Remove obsolete backend files. Keep .nojekyll.
2. In repository Settings > Pages choose Deploy from a branch, main, /(root). Wait for deployment. Enable HTTPS.
3. In GitHub Settings > Developer settings > Personal access tokens > Fine-grained tokens create an expiring token for this repository only, with Contents read/write and Metadata read. Do not commit or share it. Branch protection must permit your account to commit directly.
4. Visit https://b13-testing.github.io/photo_website/admin/ and enter the token. Sign out after use. The token is kept in memory only. Revoke it if compromised.
5. Replace sample illustrations using the studio. Keep original photos offline. Edit biography, services, privacy and contact email.

## Limits and security
The admin HTML is public; GitHub authorizes writes. This is not a private login server. Unlisted images and repository history are public in a public repository. Never upload confidential images or secrets. No contact form backend; contact uses email. Collections are derived from categories. GitHub Pages rebuilds asynchronously; check repository Actions/Pages deployment. Upload and metadata commits are separate, so a failed operation may leave an orphan file; inspect images/ and gallery.json before retrying. Avoid simultaneous editors. GitHub Pages limits and terms apply; check https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits. No external fonts or scripts required.

## Acceptance checklist
Verify all pages and mobile navigation, gallery filtering and keyboard lightbox; connect with token; upload, edit, replace, unlist, publish and delete a test photo; verify public deployment after each change; check unauthorized API writes fail; revoke test token. Live GitHub and browser integration have not been tested here. This is a deployment candidate, not a certified production release.
