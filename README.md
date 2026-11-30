# This Cycle — Journal ordering website

GitHub Pages source for **https://preorder.thiscycleco.com/**.

## Pages

- `/` — main journal information and Stripe ordering page
- `/free-test/` — genuine three-page PDF journal excerpt with Formspree email form
- `/thank-you/` — Stripe thank-you and optional sharing page
- `/just-ordered/` — shareable "I just ordered" page

## Launch-language transition

The GitHub-hosted pages switch from pre-launch wording to evergreen ordering language automatically at **November 30, 2026, 12:00 a.m. America/Chicago (CST, UTC-06:00)**.

The cutover is implemented in public, client-side JavaScript in `index.html`, `free-test/index.html`, and `thank-you/index.html`. It applies on page load and while a tab remains open. There is no scheduled GitHub workflow. The visitor's device clock controls the transition. Before midnight the original countdown and pre-order copy remain visible; after midnight, the timer is removed from view and product/fulfillment language takes over. Page titles and descriptions are evergreen now.

**$24.99 is unchanged.** The Stripe Payment Link remains the same. Payment is collected at checkout. Language does not assert production completion, stock on hand, or immediate shipping.

## Fulfillment

November 30 is the planned start of the first production run, **not a shipping date**. Update shipping and availability information as actual production/fulfillment facts become available.

## Other website

The main marketing homepage at `thiscycleco.com` is hosted separately on Squarespace. This GitHub change does not modify Squarespace banners or other Squarespace content; those need their own update.

## Hosting

GitHub Pages deploys from `main` with the custom domain in `CNAME`: `preorder.thiscycleco.com`. HTTPS/DNS is configured in GitHub Pages settings.

## Analytics

GA4 measurement ID `G-FQJ8WPHHRH` is retained. The Stripe link and existing event tracking are retained.
