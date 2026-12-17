# Betta Business Climate Nigeria Limited — Netlify edition

## GitHub and Netlify deployment
1. Extract this ZIP. Upload its contents (including `assets/` and `netlify.toml`) to the root of your GitHub repository; commit to `main`. If replacing an older version, delete `contact-submit.php` and `.htaccess` from the repository.
2. In Netlify, import an existing project from GitHub, choose the repository and main branch. Leave base directory and build command blank; publish directory is `.`. Deploy.
3. Open the project Forms tab and enable form detection if disabled. Redeploy after enabling. Confirm `betta-enquiries` is detected.
4. Under Forms > Submission notifications, add an email notification for your official company email. No SMTP password is needed.
5. Visit the deployed Contact page, submit a realistic test enquiry and confirm it appears in Forms > Verified submissions and arrives by email. Check spam if missing.
6. Connect your custom domain using Netlify Domain management, and confirm HTTPS. Update absolute SEO/social image URLs once domain is known.

## Maintenance
- `assets/js/projects-data.js`: projects; `assets/js/blog-data.js`: articles. No fabricated entries are included.
- `index.html`: Related Companies; `contact.html`: official contact details and privacy information.
- Five HTML pages only. No PHP, npm, frameworks or build command needed.
- Local preview supports layout, not live submissions. Netlify Forms handles submission storage and spam filtering; native browser validation is retained, but custom PHP validation and rate limits are not carried over. Review your Netlify plan and form usage limits.
- Confirm company facts, images and privacy wording before public launch. Live form delivery and deployed browser/performance testing must be verified after deployment.

Official docs: https://docs.netlify.com/manage/forms/setup/ and https://docs.netlify.com/manage/forms/notifications/
