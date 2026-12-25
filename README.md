# Website Migration SEO Checklist

Use this when a site changes domain, platform, URLs or design. Check redirects twice.

Need this done for you? [Message me on LinkedIn](https://www.linkedin.com/in/dilipkumar06/).

## Before launch
- [ ] Record a baseline: clicks, impressions, top pages and top queries from Search Console
- [ ] Crawl the old site and save every URL, title and status code
- [ ] Add URLs from the sitemap, Analytics and Search Console that the crawl missed
- [ ] Map each old URL to its closest new page (see `redirect-map-template.csv`)
- [ ] Keep the staging site private (password protection is safest)
- [ ] Back up the old site and test the restore

## Launch day
- [ ] Apply permanent (301) redirects
- [ ] Remove staging `noindex` tags and `robots.txt` blocks
- [ ] Check canonical tags point to new URLs
- [ ] Update internal links so they do not go through redirects
- [ ] Publish and submit the new sitemap
- [ ] For a domain change, use the Change of Address tool in Search Console

## After launch
- [ ] Day 1: test every mapped redirect
- [ ] Week 1: check server errors and 404s daily
- [ ] Weeks 2 to 8: compare indexing and clicks with the baseline
- [ ] Keep redirects in place for at least a year

## Rules for the redirect map
1. One old URL goes straight to one new URL, with no chains
2. Do not send everything to the home page
3. If a page has no replacement, let it return 404 or 410

Traffic can move during any migration. A checklist lowers the risk but cannot remove it.

## Need help?

**Free:** stuck using this checklist? [Open an issue](https://github.com/dilipkumar06/website-migration-seo-checklist/issues) and describe what happened. I'll help you there.

**Done for you:** Moving or redesigning your site? I can plan and check the migration to protect your search traffic. I've worked in SEO since 2020. [Message me on LinkedIn](https://www.linkedin.com/in/dilipkumar06/) with your website address, and I'll suggest a package and quote.
