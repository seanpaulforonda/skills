# External and Hosting Checks

Include only the items below that apply to the detected stack. Give the user a short, concrete step to verify each item on the deployed site. Never mark these pass or fail from local files.

## All Websites and Web Apps

* [ ] HTTPS redirect: Open `http://yourdomain.com` in a private window or run `curl -I http://yourdomain.com` and confirm it redirects to `https://` with a valid certificate.
* [ ] Security headers: Open browser DevTools, go to the Network tab, click the main document request, and check Response Headers for `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, and `X-Content-Type-Options`.
* [ ] Live performance: Paste your deployed URL into `pagespeed.web.dev` and review both the Mobile and Desktop reports.
* [ ] Search indexing: Add your domain in Google Search Console, submit your `sitemap.xml`, and run URL Inspection on the home page.
* [ ] Social previews: Paste your live URL into `opengraph.xyz` and the LinkedIn Post Inspector to confirm the title, description, and image load.
* [ ] Real device check: Open the deployed URL on a physical phone and test scrolling, tap targets, and interactive controls.
* [ ] Live analytics: Visit the deployed URL in a private window and confirm the page view appears in your analytics dashboard.

## Full Stack Apps (Auth, Database, Payments)

* [ ] Transactional emails: Trigger signup, login, and password reset on the live domain and confirm the emails arrive in a real inbox, not spam.
* [ ] Database backups: Open your hosting or database dashboard, confirm automated backups are enabled, and check the timestamp of the latest snapshot.
* [ ] Error monitoring: Trigger a test error on the deployed app and confirm it shows up in Sentry, LogRocket, or your server logs.
* [ ] Payments and webhooks: Complete one test checkout, confirm the webhook returns HTTP 200 in your payment dashboard, and verify double clicking pay does not create a duplicate charge.
* [ ] Uptime monitoring: Confirm an external uptime check pings your live domain or health endpoint and alerts you if it goes down.
* [ ] Rollback readiness: Confirm you can revert to the previous deployment in one step on your host if a release breaks production.
