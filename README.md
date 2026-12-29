# Trainbook 2027 — iPhone setup

## What this package does

This is a small static web app with a home-screen icon and offline app-shell caching. It needs to be published at an HTTPS address before Safari can install it as a web app.

The plan and exercise code will be visible at the public website address. Workout logs, measurements, and photos are stored in Safari on the device and are not uploaded to the website. Do not upload an exported Trainbook backup to the public repository; it may contain your private entries and photos.

## Simple GitHub Pages route

1. On a computer, sign in to GitHub. If you need an account, ask a parent or guardian to help you set it up.
2. Create a new repository named trainbook-phone. Choose Public so GitHub Free can publish its Pages site.
3. Extract trainbook-iphone.zip on the computer.
4. In the new repository, choose Add file → Upload files. Upload the files inside the extracted trainbook-iphone folder: index.html, manifest.webmanifest, sw.js, icon-180.png, and this README.
5. Commit the uploaded files to the main branch.
6. Open Settings → Pages. Under Build and deployment, choose Deploy from a branch, select main and /(root), then save.
7. When GitHub shows the published site address, open that HTTPS address in Safari on the iPhone.
8. In Safari tap Share → Add to Home Screen, turn on Open as Web App, then tap Add.

If GitHub's page layout changes, follow its official GitHub Pages quickstart: https://docs.github.com/en/pages/quickstart

## Data backup

Use Export data inside Trainbook to save a backup. Keep the downloaded JSON private. Browser data does not automatically move to a new phone.
Refresh Pages,
