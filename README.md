# BDSTTM Website

A responsive, static Bangla website for the proposed student-teacher effort initiative.

## Files
- `index.html` — page content
- `style.css` — layout and styling
- `script.js` — mobile menu and current year
- `assets/favicon.svg` — site icon

## Publish free with Cloudflare Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository named `bdsttm-website`.
3. Upload all files and folders from this package to the repository root.
4. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
5. Select the repository. Framework preset: **None**. Build command: leave blank. Build output directory: `/` (or `.` if requested).
6. Deploy. Cloudflare will provide a temporary `*.pages.dev` address.
7. After `bdsttm.orgs.bd` is approved, add it in the Pages project under **Custom domains** and follow Cloudflare's DNS instructions. Do not change existing DNS records unless you know they are unused.

## Notes
- No paid hosting or build step is required.
- The site deliberately describes the material as proposals, not as an officially approved policy.
- Replace/add contact details and approved PDFs only after the relevant responsible people confirm them.
- Google Fonts is used as an optional font enhancement; the site remains readable if it is unavailable.
