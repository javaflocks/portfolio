# Sher Singh Portfolio — Hosting Guide

This is a static website. The `build` folder is ready to upload to a static hosting provider.

## Test locally

From this `build` folder, run:

```bash
python3 -m http.server 8080
```

Open `[Portfolio] (https://javaflocks.github.io/portfolio/)`.

## GitHub Pages

1. Create a GitHub repository.
2. Upload everything inside this `build` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the main branch and `/root`, then save.
6. GitHub will provide the public URL.

## Netlify

1. Open [Netlify](https://app.netlify.com/).
2. Choose **Add new site → Deploy manually**.
3. Drag the entire `build` folder into the upload area.
4. Netlify will provide a public URL; you can add a custom domain from **Domain management**.

## Vercel

1. Create a new project at [Vercel](https://vercel.com/).
2. Import the GitHub repository containing the site.
3. Leave the framework preset as **Other**.
4. Set the output directory to `.` if prompted.
5. Deploy.

The site has no build dependencies or server-side code.
