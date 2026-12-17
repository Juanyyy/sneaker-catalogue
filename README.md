# Fresh Finds ZA — Launch candidate (copy polish)

Approved monochrome storefront. Eight models and 27 colourways at initial release. No checkout, no backend, no third-party product image links. All product images are local. WhatsApp number: +27 60 879 1111 (verify before going live).

## Preview
Extract this ZIP and open `index.html` in Chrome or Edge. For a production-like check, serve the extracted directory with a static HTTP server. The public website consists of the files in this ZIP. Keep the separate Product Manager HTML offline; never upload it to the public repository.

## Initial deployment
1. Back up the existing GitHub repository and Shopify products, theme, orders and relevant billing records. Keep the live store intact.
2. Use GitHub Desktop or the GitHub website to commit the extracted files to a new branch; keep the old branch/history. Remove obsolete storefront files from the intended production tree after backup, and preserve unrelated repository configuration. Do not upload the ZIP itself.
3. In Cloudflare Pages, import the GitHub repository, select the intended production branch, no framework, no build command (or `exit 0` if a command is required), and repository root (`.`) as the output directory. Test the generated preview URL before switching production or the domain. Cloudflare may recommend Workers for new projects; use Pages if available or configure equivalent static asset hosting.
4. Verify image rights, product naming/availability, contact details, delivery and returns information, privacy and consumer-facing policies before public launch. Verify every WhatsApp link on a real phone.
5. Add the existing custom domain in the hosting dashboard. For an apex domain on Pages, Cloudflare requires its nameservers; preserve all mail and other DNS records, including MX, SPF, DKIM and DMARC, before any change. Do not guess DNS records. Verify HTTPS, root and www, and email after cutover. Only then deactivate Shopify after checking billing/app subscriptions and backups.

Official references: https://developers.cloudflare.com/pages/get-started/git-integration/ and https://developers.cloudflare.com/pages/configuration/custom-domains/.

## Product updates (no coding)
Open the separate Fresh Finds ZA Product Manager HTML in Chrome or Edge. Load the most recent website ZIP (the manager starts with the initial approved catalogue). Add/edit/remove a colourway, choose an image, save the change, and open a preview. Export a complete updated website ZIP. Keep this ZIP as the source of truth. Extract the contents into your local website repository and commit them on a preview branch. After testing, merge to production. Cloudflare automatically deploys when configured. Old images left in the repo are not displayed unless referenced; remove obsolete files separately if desired. Never overwrite work from a newer repository revision with an older ZIP.

For changes to layout, banners, wording or behavior, give ChatGPT the latest website ZIP, or connect GitHub if supported; review the new preview, then publish. Reload the new ZIP in the manager before making more changes. Git history and saved ZIPs provide rollback. No account secrets or customer data are stored in the manager.
