# UK–US marketing sync, December 2026

Risk class: **Protected**. The update changes privacy disclosures and a request journey. Source: UK `main` `60ec5eccd5c425558c875d5909ca7fc8241f833b`; target base: US `main` `af168c7`. Previous sync: US PR #9, UK `2bb9a24`.

## Intentional regional differences

The US site retains `waiausa.com` self-canonicals, `en-US`, UK regional alternates, its sitemap and robot rules, optional separate US Cloudflare token, US-prefixed WAIA enquiry attribution, and the existing no-currency pricing position. Nineteen Point Two Limited remains the UK operator. The application sign-in and Visibility Check assessment remain UK-hosted. US `/check/` and `/results/` redirect to the UK routes; `/access/` forwards a valid token to the UK service without redemption on the US origin. No UK Worker, Apps Script, Tally configuration or live service was changed here.

The current US request landing links to the same Tally form as UK. The legacy `/start/` route redirects to that form with an accessible fallback. Retaining the shared Tally form and deferring request-level US attribution is an intentional decision: the form has no documented US source field, so this repository cannot claim that individual requests carry regional origin. Aggregate US page paths distinguish entry traffic. Any future request-level attribution needs separate approval, form/backend work and an owner-controlled submission check. WAIA enquiries retain the separate `us_*` attribution path.

The US copy uses American spelling. The approved learning catalogue and Toolkit remain supporting capabilities of the evidence-led proposition. Product screenshots depict the UK demonstration organization, without asserting a US customer outcome. The mobile Learning image remains the previous approved capture, as in UK. An inherited Insights article retains a GBP worked example for now. It is illustrative and is not a WAIA product pricing statement.

## Verification

`node scripts/build-site.mjs` produced 35 public HTML pages and 50 referenced assets. `node --test scripts/*.test.mjs` passed all 78 tests. The suite checks generated Insights parity, local links, metadata, sitemap, regional URLs, source attribution, the US analytics token boundary, and the access bridge. `git diff --check` passed. The Pricing page contains no currency figure. All 17 unique external `href` variants were inventoried; the primary Tally forms, UK sign-in and DPA loaded in a browser, and the remaining cited source pages were checked through web access. No form was submitted.

### Final review, 8 December 2026

The US notices now specify that the optional-action association cookie is first-party to `waia.co.uk` and is not set by `waiausa.com`. The Privacy Notice explains the shared Tally request, UK-operated access and assessment, providers, and potentially international supplier processing, with the transfer safeguards in section 10. These are disclosures of the existing journey, not service changes. The shared Tally form and illustrative GBP article example remain as decided above.

All 78 repository tests passed again. A production-branch simulation, `CF_PAGES_BRANCH=main node scripts/build-site.mjs`, built 35 pages and 50 assets; the generated notices contained the final wording. `git diff --check` passed. The repository has no GitHub Actions deployment workflow or GitHub deployment records. Its documented deployment path is Cloudflare Pages Git integration with `main` as the production branch, `node scripts/build-site.mjs` as the command and `dist` as the output. The build uses `CF_PAGES_BRANCH` only for the optional US analytics token and does not depend on the merge commit's ancestry or SHA. A squash merge to `main` is therefore compatible with this build path. Cloudflare's hosted project connection and automatic production deployment setting are outside this repository and were not changed or independently verified in this review.

Full-page captures were made at 1440 × 900 and 390 × 844. All images loaded after scrolling; measured document widths matched both viewports on every captured page. The mobile menu expanded and exposed its links. No browser console errors were seen on the checked pages.

| Page | Desktop comparison | Mobile comparison |
| --- | --- | --- |
| Home | [UK](uk-us-sync-2026-12/screenshots/uk-home-1440.jpg) · [US](uk-us-sync-2026-12/screenshots/us-home-1440.jpg) | [UK](uk-us-sync-2026-12/screenshots/uk-home-390.jpg) · [US](uk-us-sync-2026-12/screenshots/us-home-390.jpg) |
| How it works | [UK](uk-us-sync-2026-12/screenshots/uk-how-it-works-1440.jpg) · [US](uk-us-sync-2026-12/screenshots/us-how-it-works-1440.jpg) | [UK](uk-us-sync-2026-12/screenshots/uk-how-it-works-390.jpg) · [US](uk-us-sync-2026-12/screenshots/us-how-it-works-390.jpg) |
| Visibility Check | [UK](uk-us-sync-2026-12/screenshots/uk-visibility-check-1440.jpg) · [US](uk-us-sync-2026-12/screenshots/us-visibility-check-1440.jpg) | [UK](uk-us-sync-2026-12/screenshots/uk-visibility-check-390.jpg) · [US](uk-us-sync-2026-12/screenshots/us-visibility-check-390.jpg) |
| See WAIA | [US](uk-us-sync-2026-12/screenshots/us-see-waia-1440.jpg) | [US](uk-us-sync-2026-12/screenshots/us-see-waia-390.jpg) |
| Data & privacy | [US](uk-us-sync-2026-12/screenshots/us-data-privacy-1440.jpg) | [US](uk-us-sync-2026-12/screenshots/us-data-privacy-390.jpg) |
| Privacy Notice | [US](uk-us-sync-2026-12/screenshots/us-privacy-1440.jpg) | [US](uk-us-sync-2026-12/screenshots/us-privacy-390.jpg) |
| Cookie Notice | [US](uk-us-sync-2026-12/screenshots/us-cookies-1440.jpg) | [US](uk-us-sync-2026-12/screenshots/us-cookies-390.jpg) |

Live form submissions, token redemption, optional sharing/contact, supplier retention, hosted redirects and final Cloudflare settings require owner-operated checks after approval. The US repository's excluded historical Worker and assessment source is not a test of the current UK service; the current UK repository owns those implementations.

Human supervision: owner review of cross-border legal/privacy wording and deployment after an approved merge. Rework: test expectations updated for responsive WebP and the Tally redirect. Escaped defects: none known in the static build; live service behavior remains outside local verification.
