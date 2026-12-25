# DhyanshEdu marketing website

Public marketing site for DhyanshEdu online Maths classes (Classes 4–12).

This repository is the static site only. The learning portal and the AI Math Solver live in separate repositories and are deployed separately.

## Live URLs

| URL | What it is |
| --- | --- |
| https://dhyanshedu.com/ | Main public homepage |
| https://dhyanshedu.com/uae/ | UAE landing page |
| https://dhyanshedu.com/privacy.html | Privacy Policy |
| https://dhyanshedu.com/terms.html | Terms of Service |
| https://dhyanshedu.com/robots.txt | Crawler rules. Allows the public site and disallows `/global-preview/` |
| https://dhyanshedu.com/sitemap.xml | Sitemap for `/`, `/uae/`, `/privacy.html` and `/terms.html` |
| https://dhyanshedu.com/global-preview/ | Older global homepage preview. Marked `noindex, nofollow, noarchive` in the page and disallowed in `robots.txt` |

Related products, not served from this repository:

- Learning and exam portal: https://portal.dhyanshedu.com
- AI Math Solver: https://mathwrite.dhyanshedu.com

## Hosting and DNS

- Host: GitHub Pages, published from the `main` branch, repository root.
- Custom domain: `dhyanshedu.com`, set by the `CNAME` file.
- HTTPS is enforced on GitHub Pages.
- DNS for `dhyanshedu.com` is hosted at GoDaddy (`ns41.domaincontrol.com` and `ns42.domaincontrol.com`). The apex `A` records point at GitHub Pages.
- `_headers` defines baseline security headers and an `X-Robots-Tag` for `/global-preview/`. GitHub Pages does not apply a `_headers` file, so those response headers are not sent by the current host. The `noindex` meta tag inside `/global-preview/` and the `robots.txt` disallow still apply.

A push or merge to `main` publishes the site. There is no separate build step.

## API integration

The homepage and the UAE page call the public API through the proxy Worker:

`https://dhyanshedu-api-proxy.dhyanshedu.workers.dev`

Used for:

- Published fee plans: `GET /api/public/fee-plans?country=...`
- Website enquiries: `POST /api/public/enquiries`

The proxy forwards those requests to the `dhyanshedu-api` Worker through a Cloudflare service binding. Browser code in this repository should keep calling the proxy, not the API Worker directly. The API Worker source lives in `dhyanshedu-lab/dhyanshedu-exam-portal`.

## Deploy

1. Open a branch from `main` and make the change.
2. Open a pull request into `main`. Do not push content changes straight to `main` unless that has been agreed.
3. After review, merge the pull request.
4. GitHub Pages rebuilds from `main` automatically, usually within a few minutes.
5. Check the live URLs above, including `/uae/`, `/privacy.html`, `/terms.html`, `/robots.txt` and `/sitemap.xml` when those files changed.

## Rollback

GitHub Pages has no separate release switch. Roll back by reverting the commit on `main`. Pages then redeploys the reverted tree.

For a merge commit:

```bash
git checkout main
git pull origin main
git revert -m 1 <merge-commit-sha>
git push origin main
```

For a normal (non-merge) commit, omit `-m 1`:

```bash
git revert <commit-sha>
git push origin main
```

Prefer a revert pull request when the change should be reviewed before it goes live. After Pages finishes, confirm the live pages match the previous content.

Do not rewrite `main` history with a force-push to roll back.
