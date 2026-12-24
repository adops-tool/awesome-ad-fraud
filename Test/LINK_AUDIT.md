# Link Audit

**Date:** 2026-12-24 (UTC)
**Scope:** The 199 resource entries in `README.md` (124 GitHub and 75 non-GitHub links), plus supporting Markdown links and badges.

## Audit policy

A link was removed only when its broken state was confirmed, such as a consistent HTTP 404 response together with a “Repository not found” result. Redirects, temporary server errors, parser failures, and other inconclusive results were retained.

No new confirmed-broken resource entries were removed in this pass. The README structure and all 199 resource entries remain intact. The previously confirmed dead `https://github.com/techinz/browsers-benchmark` entry is already absent from this branch.

## Inconclusive checks — retained for manual review

| Resource | URL | Observation | Disposition |
| --- | --- | --- | --- |
| DataDome | `https://datadome.co` | Repeated automated fetch attempts returned HTTP 500. There was no definitive 404 or permanent-not-found response. | Retained; recheck manually later. |
| Fraud Prevention in Online Digital Advertising (Springer, 2017) | `https://link.springer.com/book/10.1007/978-3-319-56793-8` | The automated page fetch failed. An independent search located the exact book page and its DOI, so the link was not proven broken. | Retained; automated fetching remains inconclusive. |

These entries are not assertions about the reputation of the websites. They document only the availability checks that could not be completed confidently.

## Redirects and changed destinations — retained

The following links open successfully after a redirect, but the destination differs from the original URL. They are documented so maintainers can decide whether to update them in a separate change.

| Resource | Original URL | Observed destination / nuance |
| --- | --- | --- |
| camoufox | `https://github.com/daijro/camoufox` | GitHub reports the repository as renamed to `daijro/camoucat`; the redirected page returns HTTP 200. |
| SupplyChain Object (schain) | `https://github.com/InteractiveAdvertisingBureau/openrtb/blob/master/supplychainobject.md` | The browser URL redirects to `https://github.com/InteractiveAdvertisingBureau/openrtb/blob/main/supplychainobject.md` and returns HTTP 200. The GitHub API reports that the `master` ref itself is absent, so the API result alone is not a valid removal criterion. |
| Cloudflare Bot Management | `https://www.cloudflare.com/application-services/products/bot-management/` | Redirects to `https://www.cloudflare.com/products/bot-mitigation/` and returns HTTP 200. |
| Cloudflare Turnstile | `https://www.cloudflare.com/application-services/products/turnstile/` | Redirects to `https://www.cloudflare.com/products/turnstile/` and returns HTTP 200. |
| Adjust Fraud Prevention Suite | `https://www.adjust.com/product/fraud-prevention/` | Redirects to `https://www.adjust.com/solutions/fraud-prevention/` and returns HTTP 200. |
| Airbridge | `https://www.airbridge.io` | Redirects to the localized `https://www.airbridge.io/en` page and returns HTTP 200. |
| AppsFlyer Protect360 | `https://www.appsflyer.com/products/fraud-protection/` | Redirects to `https://www.appsflyer.com/products/measurement/fraud-protection/` and returns HTTP 200. |
| ads.cert 2.0 | `https://iabtechlab.com/standards/ads-cert/` | Redirects to `https://iabtechlab.com/ads-cert/` and returns HTTP 200. |
| IAB Tech Lab — De-mystifying app-ads.txt | `https://iabtechlab.com/blog/demystifying-app-ads-txt/` | Redirects to `https://iabtechlab.com/demystifying-app-ads-txt/` and returns HTTP 200. |
| Google Ad Traffic Quality | `https://www.google.com/ads/adtrafficquality/` | Redirects to `https://support.google.com/google-ads/answer/11182074`, an “About invalid traffic” help article rather than the original landing page. Retained, but the content change warrants manual review. |
| Meta Pixel Helper | `https://developers.facebook.com/docs/meta-pixel/support/pixel-helper/` | Redirects to `https://developers.facebook.com/documentation/meta-pixel/support/meta-ads-data-advisor`, titled “Meta Ads Data Advisor,” rather than the named Pixel Helper page. Retained because it does not return a confirmed 404, but this is a significant content mismatch for manual review. |
| Awesome badge target | `https://awesome.re` | Redirects to `https://github.com/sindresorhus/awesome#readme` and opens successfully. This is a supporting badge target, not a resource-list entry. |

Routine trailing-slash and `www`/non-`www` normalization redirects were also observed. They were not treated as broken links.

## Supporting SVG badges and parser limitations

The page-fetch tool returned HTTP 500 for the following SVG badge URLs while attempting to parse them. This is not evidence of a confirmed broken link, so no badge or resource entry was removed:

- `https://awesome.re/badge.svg`
- `https://img.shields.io/badge/PRs-welcome-brightgreen.svg`
- `https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg`
- `https://img.shields.io/badge/PRs-welcome-3e80ed?style=for-the-badge&logo=github&logoColor=white`
- `https://img.shields.io/badge/Open_Source-Yes-brightgreen?style=for-the-badge&logo=open-source&logoColor=white`
- `https://img.shields.io/badge/Contributor_Covenant-2.1-4baaaa?style=for-the-badge&logo=opensourceinitiative&logoColor=white`
- `https://img.shields.io/badge/Be-Kind-brightgreen?style=for-the-badge&logo=heart&logoColor=white`

The GitHub-hosted SVG badge targets were checked separately and returned HTTP 200. All local `image/...` references in the Markdown files exist.
