# geraldfraas.github.io: notes for Claude

This repo is the landing page for the owner's browser tools, served at https://cameronstoolkit.com/ by GitHub Pages (branch `main`; the domain is set by the `CNAME` file). It is a user site, so geraldfraas.github.io now redirects to the custom domain.

- The owner wants his name kept off the pages (12/2): the heading and title read "Cameron's Toolkit". Do not add his name, or a "made by" line with it, back to any page.
- `index.html`: one static page, ASCII only, no outside fonts; the only outside script is Google Tag Manager (GTM-58H94WWH), added 12/8 to every live page at the owner's request. It describes the tools and links to https://compare.cameronstoolkit.com/ (repo BillCompare) and https://redline.cameronstoolkit.com/ (repo NE-Redliner). Whip Sheet (repo WhipSheet, planned https://whip.cameronstoolkit.com/) was added 12/20/2026 as a card with an "In development" badge and NO link, because the site was not live yet. When whip. is live (Pages on, Cloudflare CNAME `whip` DNS only, HTTPS enforced), turn its name into a link and remove the badge. Status badges are for tools that are not live; live tools carry none.
- `google37260fda5930d257.html`: Google Search Console verification file. Leave it.
- Keep wording plain: both tools run in the browser, nothing is uploaded, no accounts and no software downloads. No claim of affiliation and no "not official" disclaimer (owner's decision).
- DNS is at Cloudflare, every record "DNS only" (grey cloud), because the proxy breaks GitHub's HTTPS certificate. Keep the TXT records for GitHub Pages and Search Console. Each tool repo has its own `CNAME` file (compare. and redline. subdomains).
- History: Chrome flagged geraldfraas.github.io as a deceptive site on 11/30. This repo was created 12/2 so the root had a real page and could be verified in Search Console. A review of the old host was pending on 12/2. Search Console shows no issue on cameronstoolkit.com.
