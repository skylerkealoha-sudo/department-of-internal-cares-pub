# Department of Internal Cares — Website Portal

A static, responsive, government-inspired **fictional satirical** portal. It is not a government website, does not represent a public agency, and does not provide services.

## Included
- `index.html` — portal homepage and navigation
- `notice.html` — full published notice
- `styles.css` — responsive visual design
- `script.js` — mobile navigation
- `assets/seal.svg` — original fictional department seal

## Publish free with Cloudflare Pages (recommended)
1. Create a free account at https://dash.cloudflare.com/sign-up
2. Create a GitHub account at https://github.com/signup if you do not already have one.
3. Create a new GitHub repository, for example `department-of-internal-cares`.
4. Upload **all files and folders inside this project** to the repository. `index.html` must be at the repository root.
5. In Cloudflare, open **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
6. Select your GitHub repository.
7. For a plain static site, choose **None** as the framework preset. Leave build command blank. Set the build output directory to `/` (or `.` if the UI requires it).
8. Click **Save and Deploy**.
9. Cloudflare will provide a free address similar to `department-of-internal-cares.pages.dev`. You can change the project name in Pages settings if the name is available.
10. Future commits pushed to the connected GitHub repository will trigger a new deployment.

## Quick alternative: GitHub Pages
1. Create a repository named `department-of-internal-cares`.
2. Upload the project files to the repository root.
3. Open repository **Settings** → **Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. GitHub will publish the site at a free `github.io` address.

## Before publishing
- Replace the demo email link (`hello@example.com`) or remove it. It does not currently submit messages.
- Do not add real personal, medical, case, or service-provider information to this public website.
- Keep the visible fictional/satirical disclosure. Do not imitate a real agency's seal, identity, or official communications.
- Free hosting is subject to the provider's current terms and limits. A custom `.com` domain is generally not free; the provider subdomain is.
