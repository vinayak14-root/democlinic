# DemoDental Clinic

A premium static dental-clinic demo website for Yash Kurade.

## Files

- `index.html` — page structure and SEO metadata
- `styles.css` — responsive design, animations, and layout
- `script.js` — booking modal, WhatsApp message, FAQ, carousel, and mobile menu
- `vercel.json` — clean URLs and security headers
- `robots.txt` — crawler rules and sitemap location
- `sitemap.xml` — starter sitemap

## Run locally

Open `index.html` directly in a browser. No build step or package installation is required.

## Publish to GitHub

1. Create a new empty GitHub repository.
2. Upload every file in this folder to the repository root.
3. Commit the files.

## Publish to Vercel

1. In Vercel, choose **Add New → Project**.
2. Import the GitHub repository.
3. Keep the framework preset as **Other** or **No Framework**.
4. Leave the build command empty.
5. Set the output directory to `.` if Vercel asks for one.
6. Deploy.

## Google Search Console ownership

1. Add the exact production domain in Google Search Console.
2. Choose **HTML tag** verification.
3. Copy only the token value from Google.
4. Replace `REPLACE_WITH_YOUR_GOOGLE_SEARCH_CONSOLE_TOKEN` in `index.html`.
5. Replace `https://your-domain.com/` in `index.html`, `robots.txt`, and `sitemap.xml` with the real domain.
6. Redeploy Vercel, then click **Verify** in Search Console.
7. Submit `https://your-domain.com/sitemap.xml` in Search Console.

## Security notes

- No API keys, passwords, or server credentials are included.
- The site is static, so there is no open application server in the project.
- Vercel headers restrict framing, unsafe objects, browser permissions, and unapproved script sources.
- The WhatsApp booking link intentionally sends the form details to the clinic number `8983472076` after the visitor submits the form.
- Replace the placeholder domain and Google token before launch.

<meta name="google-site-verification" content="r7OXFQsi_G3ex5UqZQBiWWGFvymd6KPbZL-TYpvkJzc" />

