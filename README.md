# IronModus Finance prototype: files for Vercel

Put these three files at the top level of your GitHub repository (not inside a folder):

- `index.html`: the sign-in page. Vercel shows it at your main address.
- `dashboard.html`: the dashboard. It opens after you sign in.
- `teton-range.jpg`: the picture on the sign-in page.

Delete the old dashboard file from the repository (for example `IronModus Finance Dashboard Prototype.html`), and `comments.js` if it is there. Commit, and Vercel deploys again by itself.

## Why you saw 404 NOT_FOUND

Vercel shows the file called `index.html` at a site's main address. Your repository had no `index.html`, so the address had nothing to show. With these files, the main address opens the sign-in page.

If the files have to stay in a folder, open the project on Vercel, go to Settings > Build and Deployment, and set Root Directory to that folder.

## How the flow works

1. The main address opens the sign-in page.
2. After email, password and two-factor code, the dashboard opens.
3. Sign out (top right, under your name) brings you back to the sign-in page.

Demo sign-in: peter@aerialtitans.com, password IronModus2026, two-factor code 246810. The other sample users are listed in `index.html` (ACCOUNTS); they all use the same password.

This is a prototype: the sign-in check runs in the page with sample users, so it is not real security.
