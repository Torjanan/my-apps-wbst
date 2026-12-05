# My Apps — free GitHub Pages + Releases

This version uses a static website hosted on GitHub Pages and APK files attached to GitHub Releases. The site reads public releases from GitHub's API, so a new published release appears automatically when the page is refreshed.

## 1) Create a public GitHub repository
1. Sign in to GitHub and create a new repository named `my-apps`.
2. Set it to **Public**.
3. Upload `index.html` and `config.js` from this folder to the repository's root.

## 2) Configure the website
Open `config.js` and replace:
- `YOUR_GITHUB_USERNAME` with your GitHub username
- `YOUR_REPOSITORY_NAME` with `my-apps` (or the repository name you chose)

Save the file.

## 3) Turn on GitHub Pages
1. Open the repository's **Settings**.
2. Open **Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then Save.
5. Wait for GitHub to show the published website URL.

## 4) Add an app or publish an update
1. Open the repository and select **Releases** → **Draft a new release**.
2. Create a tag such as `focus-notes-v1.0.0`.
3. Give the release a title such as `Focus Notes`.
4. Add a short description. Optional display metadata can be added on separate lines:
   - `icon: 📝`
   - `category: Productivity`
   - `description: Simple notes app for everyday ideas.`
5. Attach the APK file under **Attach binaries**.
6. Choose **Publish release**.

The website will show published releases that include an APK. To publish an update, create another release and attach the new APK. The newest releases are shown first.

## Important limitations
- This is a public website. Anyone can view and download APK files attached to public releases.
- GitHub Pages is static hosting: it does not provide a private admin dashboard. Manage apps and updates in your GitHub repository's Releases page.
- Never put a GitHub password, personal access token, or secret key in `index.html` or `config.js`.
- GitHub has usage limits and terms for releases/assets. Do not use it as a high-volume commercial file-hosting/CDN service.
- Publish only apps you own or have permission to distribute. Users should install APKs only from sources they trust.

## Files
- `index.html` — website design and release-list loader
- `config.js` — GitHub owner/repository settings
