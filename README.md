# artificial.nyc

Source for https://artificial.nyc, Amik's personal site. Plain static HTML, no framework and no build step.

## Layout

- `src/index.html` - the home page
- `src/privacy/index.html` - the privacy policy, served at /privacy
- `vercel.json` - tells Vercel to serve `src/` as the site root

## Deploying

Edit `src/`, push to `main`, Vercel deploys to production. Any other branch gets a preview URL.

The /privacy page is linked from app sign-in screens, so it must stay live at https://artificial.nyc/privacy.
