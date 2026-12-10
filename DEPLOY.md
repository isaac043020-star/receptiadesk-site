# receptiadesk.ai — deploy summary (Dec 9, 2026)

- Repo: https://github.com/isaac043020-star/receptiadesk-site (public, branch main, Pages from root)
- Local: /workspace/business/website/receptiadesk-site/
- Files: index.html (minimal one-pager per priority change), 404.html (redirects to /), CNAME (receptiadesk.ai)
- Pages build: built. Custom domain: receptiadesk.ai
- github.io URL returns HTTP 301 -> http://receptiadesk.ai/ (expected once a custom domain is set).
  Content verified: requesting receptiadesk.ai against a GitHub Pages IP returns 200 with <h1>Receptia Desk AI LLC</h1>.

## Current DNS at Porkbun (unchanged)
- receptiadesk.ai A: 207.207.210.229, 207.207.210.107 (Porkbun parking)
- www.receptiadesk.ai CNAME: pixie.porkbun.com (Porkbun parking)

## DNS records needed at Porkbun (not changed by us)
Delete the parking records above for @ and www first (keep any MX/TXT used by email), then add:
| Type  | Host | Value |
|-------|------|-------|
| A     |      | 185.199.108.153 |
| A     |      | 185.199.109.153 |
| A     |      | 185.199.110.153 |
| A     |      | 185.199.111.153 |
| AAAA (optional) | | 2606:50c0:8000::153 / 2606:50c0:8001::153 / 2606:50c0:8002::153 / 2606:50c0:8003::153 |
| CNAME | www  | isaac043020-star.github.io |

After DNS propagates: wait for GitHub to issue the HTTPS certificate, then turn on "Enforce HTTPS" in repo Settings > Pages.

## Domain verification TXT
Not required for the site to work. Optional: GitHub profile Settings > Pages > Add a domain -> TXT at
_github-pages-challenge-isaac043020-star with the code GitHub shows. It protects against domain takeover.
