# Talk Media House

Responsive single-page marketing studio website for Klein Brakrivier and the Garden Route, South Africa. Built with HTML, CSS and vanilla JavaScript.

## Deployment

Publish the repository root using GitHub Pages (Settings → Pages → Deploy from a branch, select the actual publishing branch and / (root)). The current SEO URLs use the existing GitHub Pages project address: https://mischka-wolmarans.github.io/Talk-Media-House/ . The unrelated custom-domain file has been removed. Confirm the actual live URL before submitting to Google.

## Custom domain launch

1. Confirm the client-owned domain and preferred hostname (www or apex). Configure DNS and the custom domain in GitHub Pages; enable HTTPS. Do not reuse another client's domain.
2. Replace every occurrence of the current GitHub Pages base URL in index.html, robots.txt and sitemap.xml with the final HTTPS base URL, preserving trailing slashes and asset paths. GitHub Pages will manage CNAME when configured through Settings.
3. Confirm the live homepage, robots.txt, sitemap.xml and social preview image return HTTP 200 over HTTPS. Confirm canonical, structured data and sitemap all use the same hostname.
4. Verify the final site in Google Search Console, submit sitemap.xml and request indexing for the homepage. Use the same final URL in Google Business Profile.

## Client details to confirm

Existing website lists info@talkmediahouse.com, +27 79 674 1946, Klein Brakrivier and Instagram @talk.mediahouse. Confirm ownership and service areas with the client. Organization structured data avoids asserting a public storefront; only use a local business address if appropriate and verified.

## SEO checks

The homepage includes a descriptive title, meta description, canonical, Open Graph and Twitter metadata, Organization and WebSite JSON-LD, image alt text and dimensions. The single-page sitemap lists only the homepage; section anchors are not separate indexable pages. No analytics or verification tokens are fabricated.
