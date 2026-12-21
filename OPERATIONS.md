# How the 2.0 Air website runs

This page explains every account and moving part behind 2ohairsolutions.com, in plain language.
Anyone (person or AI helper) changing settings must update this page and add a line to the
change log at the bottom, in the same change.

## The short version

- The website's files live on **GitHub**. Every change is proposed as a "pull request" (a change
  waiting for approval), checked automatically, and only goes live when the owner merges it.
- **Cloudflare** hosts the website and runs the domain's DNS (the "address book" that tells the
  internet where the website and email live).
- **Squarespace** is still where the domain name is registered and renewed. Nothing else there is used.
- **Google Workspace** handles email. Its records live in Cloudflare's DNS.
- **Web3Forms** sends contact-form messages to the business email.

## Accounts

| What | Where | What it's for |
|---|---|---|
| GitHub | Organization `2OH-Air-Solutions`, repository `website`, owner login `2OH-air77` | Website files, automatic checks, publishing |
| Cloudflare | Account "2-OH Air Solutions" (dash.cloudflare.com) | Hosting and DNS for 2ohairsolutions.com |
| Squarespace | account.squarespace.com/domains | Domain registration and renewal only |
| Google Workspace | admin.google.com | Business email |
| Web3Forms | web3forms.com | Delivers contact-form messages by email |

Passwords are never stored in this project. Sign in to each account yourself.

## Hosting (Cloudflare)

- The website is a Cloudflare Worker named `2ohair-site`. It serves plain files only; there is no server code.
- Settings are in `wrangler.jsonc`.
- Real addresses: `2ohairsolutions.com` and `www.2ohairsolutions.com` (attached as Worker custom domains;
  Cloudflare manages their DNS records automatically).
- A Cloudflare redirect rule (Rules → Redirect Rules, "www to bare domain") sends www.2ohairsolutions.com
  to 2ohairsolutions.com, keeping the page path.
- Test address: https://2ohair-site.2ohair.workers.dev (the account's workers.dev subdomain is `2ohair`).
  Pages there point search engines to the real address, so it doesn't compete in Google.
- Each pull request gets its own preview at `https://pr-<number>-2ohair-site.2ohair.workers.dev`, marked
  "don't list in search engines". Previews are deleted when the pull request is closed.

## DNS (Cloudflare zone 2ohairsolutions.com, Free plan)

- Nameservers: `etta.ns.cloudflare.com`, `leonard.ns.cloudflare.com` (set at Squarespace on 2026-12-21).
- Email records (copied exactly from Squarespace; do not change without the owner's approval):
  - MX `2ohairsolutions.com` → `1 smtp.google.com`
  - TXT `2ohairsolutions.com` → `v=spf1 include:_spf.google.com ~all` (SPF)
  - TXT `google._domainkey` → Google's DKIM email-signing key
  - There is no DMARC record yet.
- Website records: created by Cloudflare for the Worker custom domains.
- `_domainconnect` CNAME to Squarespace: harmless leftover, DNS-only.
- DNSSEC (a security lock on the address book) was turned off at Squarespace on 2026-11-19 for the move.
  To do: turn it back on in Cloudflare (DNS → Settings → DNSSEC), then add the record it gives you at Squarespace.

## Secrets (stored in GitHub → Settings → Secrets and variables → Actions)

| Name | What it is |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare token "2-OH Air website setup". Lets the automatic publishing update the site and DNS. |
| `CLOUDFLARE_ACCOUNT_ID` | Which Cloudflare account to publish to (not secret, but kept with the others). |
| `FORM_ACCESS_KEY` | Web3Forms key that sends contact-form messages to the business email. |

On the computer used for setup, the same values are in `.env.local`, which is never uploaded.
To do: remove the extra permissions the Cloudflare token got during setup (a second "account" policy
with Agents, Containers, Observability, and similar). Website publishing only needs Workers and the DNS
permissions on this zone.

Repository variable: `INDEXNOW` (not set). Set it to `on` to tell Bing and others about updated pages after each publish.

## Automatic workflows (`.github/workflows`, change only with the owner's approval)

- **pr-checks.yml**, on every pull request:
  1. "Build and check": builds the site, checks for errors, broken links, and page titles/descriptions.
  2. "Preview, tests, and Lighthouse": publishes a preview, runs the phone and desktop tests, and scores speed,
     accessibility, and SEO (fails under 90).
- **deploy.yml**, when a change is merged into `main`: builds and publishes the site to Cloudflare.
- **pr-cleanup.yml**, when a pull request closes: deletes its preview.

`main` is protected: changes must come through a pull request, and both checks above must pass.

## Contact form

- Service: Web3Forms. Messages go to the business email listed in `src/data/business.ts`.
- Spam protection: a hidden "honeypot" field. No cookies or tracking.
- If messages stop arriving, check the Web3Forms dashboard first, then the `FORM_ACCESS_KEY` secret.

## Change log

- 2026-11-18: Hosting on Cloudflare Workers, automatic checks and publishing, branch protection (PR #1).
- 2026-12-21: Domain moved to Cloudflare DNS (nameservers switched at Squarespace). Website attached to
  2ohairsolutions.com and www.2ohairsolutions.com. This page written.
- 2026-12-21: Old Squarespace website records removed; www now redirects to 2ohairsolutions.com. Site live.
