# DemoStore: GTM + DataLayer + GA4 Practice Website

A static, responsive ecommerce and lead-generation demo website. It is designed for analytics practice and can be hosted free on GitHub Pages or Netlify.

## Included pages
- `index.html`: homepage, product listing, product search, newsletter signup
- `product.html`: product detail and `view_item`
- `cart.html`: cart and `view_cart`
- `checkout.html`: simulated checkout
- `thank-you.html`: simulated purchase confirmation
- `contact.html`: enquiry form and contact links
- `blog.html`, `blog-post.html`: SEO and Search Console practice
- `about.html`: supporting page

## Important safety / scope
This is a front-end demo. Cart data is stored in the browser's localStorage. Checkout and enquiry forms are simulated; no server receives the data, no email is sent, and no payment is processed. Never enter real personal or payment information. Do not send names, emails, phone numbers, message contents, or other personal data to GA4 or DataLayer.

## Publish free
### GitHub Pages
1. Create a GitHub account and a new public repository, e.g. `demostore-tracking-practice`.
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the published URL shown in Pages settings.

### Netlify
1. Sign in to Netlify.
2. Choose Add new site → Deploy manually.
3. Drag this project folder (or its extracted contents) into the deploy area.
4. Netlify will provide a public demo URL.

## Add Google Tag Manager
1. Create a GTM Web container.
2. Copy the GTM installation snippets from GTM.
3. Add the first script immediately after the DataLayer initialization in the `<head>` of every HTML page. Replace the comment `Add your GTM container snippet here` / `Add GTM snippet here`.
4. Add the GTM `<noscript>` iframe immediately after the opening `<body>` tag on every page.
5. Use the same container ID on all pages.
6. Publish the container only after testing in Preview mode.

Each page initializes `window.dataLayer` and pushes page metadata before the GTM snippet placeholder. Keep this order.

## Events pushed by the demo
| Event | When |
|---|---|
| `view_item` | Product detail page is rendered |
| `select_item` | Product View link is clicked |
| `add_to_cart` | Add to cart button is clicked |
| `remove_from_cart` | Remove item is clicked |
| `view_cart` | Cart page is opened |
| `begin_checkout` | Checkout page is opened with cart items |
| `add_shipping_info` | Demo checkout is submitted |
| `add_payment_info` | Demo checkout is submitted |
| `purchase` | Thank-you page loads after simulated checkout; deduplicated per demo order in session |
| `generate_lead` | Contact form passes browser validation and is submitted |
| `form_start` | User first interacts with contact/newsletter form |
| `sign_up` | Newsletter form is submitted |
| `view_search_results` | Product search field changes |
| `select_promotion` | Hero Shop CTA is clicked |

Ecommerce events use GA4-style `currency`, `value`, and `items` objects. The demo uses INR and sample product data.

## GTM setup checklist
- Create a Google Tag using your GA4 Measurement ID and fire it on All Pages.
- Create a Custom Event trigger for each event name you want to send to GA4.
- Create Data Layer Variables for `currency`, `value`, `transaction_id`, `items`, `form_name`, `lead_type`, `page_type`, `search_term`, `payment_type`, and `shipping_tier` as needed.
- Create GA4 Event tags and map event parameters.
- For ecommerce events, map `items` as an object/array variable. Do not stringify it.
- For `purchase`, set `transaction_id`, `value`, `currency`, `tax`, `shipping`, and `items`.
- Mark `generate_lead` and `purchase` as key events in GA4 if appropriate.
- Test with GTM Preview, Tag Assistant and GA4 DebugView before publishing.

## Microsoft Clarity
1. Create a Clarity project and copy its tracking code.
2. Add the Clarity script to every page (usually through GTM using a Custom HTML tag, or directly in the page).
3. Test in Clarity after the site is published.
4. Mask form fields and avoid recording sensitive information. This demo forms are simulated, but keep privacy settings enabled.

## Google Search Console
1. Publish the site first.
2. Add the published site URL as a URL-prefix property, or use a custom domain and Domain property.
3. Verify ownership using an available method (HTML file, meta tag, or DNS).
4. Submit `sitemap.xml` after deployment.
5. Inspect important URLs and monitor indexing.

## Looker Studio
1. Create a report and add the Google Analytics connector.
2. Select the GA4 property used by this site.
3. Build scorecards for users, sessions, key events, purchases, revenue, and lead events.
4. Add tables by landing page, source/medium, campaign, device category and event name.
5. Remember: Looker Studio can only report data that GA4 has actually collected.

## Search Console files
A basic `robots.txt` and `sitemap.xml` are included. After publishing, replace `YOUR-PUBLISHED-DOMAIN` in both files with the actual public URL. If using GitHub Pages, the URL will usually be `https://USERNAME.github.io/REPOSITORY/`.

## Known limitations
- This is a static site; there is no backend, database, real order management, or real payment gateway.
- A refresh or browser storage reset may clear the demo cart.
- Search Console indexing is not immediate and cannot be guaranteed.
- Google Ads conversion actions and Meta Pixel/CAPI are separate configurations; they are not automatically enabled by installing GA4/GTM.
