# IronModus prototypes

A hub page with three IronModus prototypes: Customer Journey, Admin Dashboard and Landing Page. It's ready to upload to GitHub and deploy on Vercel.

## What's in the repository

```
index.html                            Hub: three cards with previews. Your site's main address.
aerial-titans-customer-journey.html   Customer Journey
ironmodus-landing-page.html           Landing Page
ironmodus-admin-dashboard/
    index.html                        Admin Dashboard sign-in page
    dashboard.html                    Admin Dashboard, opens after you sign in
    teton-range.jpg                   Picture on the sign-in page
comments.js                           Pinned comments for the hub, Customer Journey and Landing Page
README.md, SETUP.md, CHANGELOG.md     This guide, comment setup, list of changes
```

Keep this structure. The hub cards and the dashboard sign-in use relative links, so files must stay where they are.

## 1. Upload to GitHub

1. On github.com, create a new repository. Private or public both work with Vercel.
2. Unzip the zip file. On the repository page, select **uploading an existing file** (or **Add file > Upload files**).
3. Open the unzipped folder and drag **everything inside it** onto the page, including the `ironmodus-admin-dashboard` folder. `index.html` must end up at the top level of the repository, not inside another folder.
4. Select **Commit changes**.

**Using the repository that already hosts the dashboard on its own?** Uploading this project there changes what its addresses show. The main address will show the hub, and the dashboard moves to `/ironmodus-admin-dashboard/`. To keep the dashboard-only site as it is, use a new repository. To reuse the old one, first delete its old top-level `dashboard.html`, `teton-range.jpg` and any old dashboard or `comments.js` files, then upload these files.

## 2. Connect Vercel

1. At vercel.com, select **Add New > Project** and import the repository.
2. Set **Framework Preset** to **Other**. Leave **Build Command** and **Output Directory** empty, and **Root Directory** as `./`.
3. Select **Deploy**. Vercel gives you an address like `https://your-project.vercel.app`.

Every later commit to GitHub deploys again by itself.

| Page | Address on your Vercel site |
|---|---|
| Hub | `/` |
| Customer Journey | `/aerial-titans-customer-journey.html` |
| Admin Dashboard | `/ironmodus-admin-dashboard/` (sign-in page, then the dashboard) |
| Landing Page | `/ironmodus-landing-page.html` |

## Signing in to the dashboard (demo)

Select **Continue** on the email and password steps without typing anything. The two-factor code is already filled in, so select **Verify**. You land on the dashboard as the Finance Admin. Typing one of the sample emails listed in `ironmodus-admin-dashboard/index.html` (ACCOUNTS) opens the dashboard as that person instead. **Sign out** (top right, under your name) brings you back to the sign-in page.

There's no real sign-in check, so this isn't security. It's for demos only.

## Comments

The hub, Customer Journey and Landing Page have a Comment button for pinned feedback. Comments stay in each viewer's own browser until you add Firebase or Supabase keys at the top of `comments.js`. SETUP.md section 2 has the steps. The dashboard has no comments.

## Replacing a prototype later

Replace its file or folder in the repository with the new version under the **same name**, then commit. The hub card keeps working. Each card's address is set in the `links` list near the end of the hub's `index.html`.
