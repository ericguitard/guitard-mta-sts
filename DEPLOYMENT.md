> Production hosting: Cloudflare Pages is active.
> The Pages project uses the same repository name, production branch `main`,
> Node 24, pinned pnpm, and `pnpm run check && DEPLOYMENT_SHA=$CF_PAGES_COMMIT_SHA pnpm run stage:pages`.
> Only `.pages` is published; previews are disabled. Cloudflare manages custom-domain
> certificate issuance and renewal. Existing hostname security/redirect rules remain active.
> Active repository variables are `HOSTING_PROVIDER=cloudflare-pages` and
> `CLOUDFLARE_PAGES_ORIGIN=guitard-mta-sts.pages.dev` following successful cutover.
> The daily monitor then checks the managed origin, failing below seven days remaining
> (Cloudflare begins normal renewal around thirty days). Public TLS and behavior remain
> covered by the live validator. Do not disable strict TLS or certificate verification.
>
> Rollback: restore the proxied CNAME to `ericguitard.github.io`, unset the two provider
> variables, run the retained GitHub Pages deployment, and validate production.
> The GitHub origin must still have a valid certificate before routing back to it.
> Both custom domains have active managed certificates; live validators passed after cutover.
> GitHub Pages remains an inactive rollback origin. Its certificate may expire while
> unused: verify or recover that certificate before attempting any later rollback.
> The historical GitHub Pages setup and certificate recovery instructions follow.

# Validation, Deployment, and Repository Configuration

This document is the single source of truth for policy change control, validation, release, hosting configuration, production monitoring, and rollback procedures for `mta-sts.guitard.ca`.

The policy file is security-critical. Pull requests validate the repository before merging, GitHub Pages publishes `main`, Cloudflare supplies the favicon redirect and response rules, and the live-service workflow checks production daily.

## 1. Prepare and Validate a Change

1. On GitHub, upload the changed files to a new branch created from the current `main` branch. GitHub web commits are signed by GitHub and satisfy the signed commit rule.
2. Review the branch diff for unintended policy, DNS, or public-file changes.
3. Install Node.js 24 and pnpm 11.23.0.
4. Run:

   ```text
   pnpm install --frozen-lockfile
   pnpm run check
   pnpm run validate:live
   ```

5. Open a pull request for the web-upload branch.
6. Confirm the `Validate / Validate repository` check runs automatically and succeeds.

The local checks validate formatting, HTML, CSS, JavaScript syntax, the MTA-STS policy, repository resources, documented response headers, favicon manifest, and dependency security. The live check validates DNS, TLS reporting, HTTPS, redirects, headers, policy content, non-browser client access, assets, the custom `404` response, and — where the runtime environment permits outbound port 25 — the STARTTLS certificate presented by each MX in the policy.

## 2. Control policy changes

Before changing `.well-known/mta-sts.txt`:

1. Confirm the domain's live MX records and the TLS certificates presented by every authorized exchanger.
2. If an MX migration is planned, reduce `max_age` well in advance and wait for the previous policy lifetime to expire.
3. Update and deploy the policy file first.
4. Confirm the policy URL returns `200`, does not redirect, uses `text/plain; charset=utf-8`, sends `Cache-Control: no-store`, and presents a valid HTTPS certificate.
5. Change the `_mta-sts.guitard.ca` TXT record to a new unique `id` only after the updated policy is live.
6. Review TLS aggregate reports at `smtp-tls-reports@guitard.ca` after deployment.

Changing the `404` page, CSS, `robots.txt`, documentation, or validation tooling does not require a new MTA-STS DNS `id` because those changes do not alter the policy.

## 3. Configure GitHub Pages

Under **Settings → Pages**:

1. Set the deployment source to **GitHub Actions**.
2. Keep the custom domain set to `mta-sts.guitard.ca`.
3. Keep **Enforce HTTPS** enabled.

The deployment workflow validates the repository, packages only the seven files declared in `site.manifest.json`, publishes that artifact, and then validates production. Repository source, workflows, lockfiles, and documentation are never included in the public site.

## 4. Protect `main`

Under **Settings → Rules → Rulesets → Protect main**, retain these rules:

- Restrict deletions
- Require linear history
- Require signed commits
- Require a pull request before merging
- Require the `validate` GitHub Actions status check
- Block force pushes

Required approvals are set to `0` for the solo-maintainer repository. Increase the value when an independent reviewer is available. Do not configure an administrator bypass; use a reviewed rollback pull request for emergency recovery.

Under **Settings → Actions → General**:

1. Keep GitHub-authored actions enabled. The workflows do not require third-party actions.
2. Set the default workflow permission to read repository contents and packages.
3. Leave permission for GitHub Actions to create and approve pull requests disabled unless separate automation requires it.

## 5. Configure Cloudflare delivery rules

### DNS and TLS

Confirm the following existing settings:

1. `mta-sts` is a proxied CNAME to `ericguitard.github.io`.
2. SSL/TLS mode is **Full (strict)**.
3. **Always Use HTTPS** is enabled.
4. HSTS sends at least `max-age=31536000; includeSubDomains; preload`.
5. `_mta-sts.guitard.ca` publishes the current MTA-STS policy identifier.
6. `_smtp._tls.guitard.ca` publishes the TLS reporting record.

### Origin certificate recovery

Cloudflare's public TLS certificate and GitHub Pages' origin certificate are
independent. On 2026-10-11 the live monitor returned HTTP 526 because the Pages
certificate for `mta-sts.guitard.ca` expired on 2026-10-10 at 23:01:10 UTC. All
four Pages IPv4 origins presented the expired certificate. MX STARTTLS passed;
the failure was HTTPS retrieval of the policy, not the mail exchangers.

The daily workflow now runs `node scripts/validate-origin-tls.mjs`. It resolves
`ericguitard.github.io` directly, connects to every returned IPv4 address using
the custom hostname as TLS SNI, requires normal certificate verification, and
fails when fewer than 30 days remain. Both this check and the existing public
service checks run even if one fails. Check Actions failure notifications and
address certificate warnings before expiration.

To recover a failed renewal or an expired certificate:

1. Inspect **Settings → Pages** for the custom domain, DNS check result and
   certificate provisioning status. Inspect Cloudflare DNS and rules for this
   hostname. Proxying, redirects, challenges or origin TLS enforcement may
   interfere with domain validation; confirm the actual blocker in the dashboards.
2. Confirm the CNAME target is `ericguitard.github.io`, there are no conflicting
   records, and CAA permits `letsencrypt.org` (it did during this incident).
3. If issuance requires DNS-only routing, arrange a maintenance window: this
   temporarily bypasses required Cloudflare headers and redirects, and HTTPS
   may be unavailable until Pages issues the replacement certificate. Recheck DNS
   in Pages; remove and re-add the same custom domain only if needed to restart
   provisioning. GitHub documents that issuance can take an hour.
4. Confirm `node scripts/validate-origin-tls.mjs` passes on every origin before
   restoring proxied delivery. Keep Full (strict) and Enforce HTTPS enabled for
   normal production traffic. Restore and verify Cloudflare response rules.
5. Run `node scripts/validate-live.mjs` and rerun the daily workflow. Verify
   policy retrieval with empty and Postfix user agents as well as a browser.
   Do not change the policy or its DNS identifier for a certificate-only repair.

A redeploy, cache purge, longer retries or accepting HTTP 526 does not repair
renewal. Resolve the hosting configuration that blocked issuance, or plan a move
to hosting with integrated certificate management if proxying prevents reliable
renewal. Repeated manual issuance is not a permanent fix, and disabling strict
origin verification hides the regression.

References: [GitHub custom-domain HTTPS troubleshooting](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
and [Cloudflare HTTP 526](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-526/).

Recovery on 2026-10-11 succeeded after approved temporary DNS-only routing and
removing/re-adding the custom domain in Pages. The replacement certificate was
verified on all four origins and expires 2027-01-09 at 18:00:34 UTC. Cloudflare
proxying and Pages HTTPS enforcement were restored. Live validation run
38155123936, attempt 2, passed. The policy and DNS identifier were unchanged.
Recovery does not prove future automatic renewal through the proxy; retain the
advance-expiry monitor.

### Renewal recovery on 2026-12-10

The advance-expiry monitor caught the next renewal problem while the existing
certificate was still valid. GitHub Pages reported `bad_authz` for this hostname.
During an explicitly approved maintenance window, the existing CNAME was changed
temporarily to DNS-only, and the same verified custom domain was removed and
re-added in Pages. GitHub then confirmed valid DNS, HTTPS eligibility, and no CAA
error, and issued a replacement certificate.

The renewed certificate was chain-verified on all four GitHub Pages IPv4 origins
and expires 2027-03-11 at 03:36:57 UTC (March 10 in America/Toronto).
Pages HTTPS enforcement and Cloudflare proxying were restored; Full (strict) TLS
remained enabled. The CNAME target, policy content, security rules, and DNS policy
identifier were preserved. Production and origin-certificate checks must pass
after restoration, including reruns of any checks affected by maintenance.

This is a verified renewal recovery, not proof that future automatic renewal
works through the proxy. Retain the 30-day advance-expiry monitor and arrange a
maintenance window if another renewal warning occurs.

### Redirect Rules

Keep the existing 301 redirect rule named `mta-sts.guitard.ca (redirect)` matching:

```text
lower(http.host) eq "mta-sts.guitard.ca"
and http.request.method in {"GET" "HEAD"}
and http.request.uri.path eq "/"
```

Redirect to:

```text
https://mta-sts.guitard.ca/.well-known/mta-sts.txt
```

Do not preserve the query string.

Create a second 301 redirect rule named `mta-sts.guitard.ca (favicon)` matching:

```text
lower(http.host) eq "mta-sts.guitard.ca"
and http.request.method in {"GET" "HEAD"}
and http.request.uri.path eq "/favicon.ico"
```

Redirect to `https://assets.guitard.ca/favicon.ico` and do not preserve the query string. Do not create a catch-all redirect. The MTA-STS policy endpoint must remain directly accessible without a redirect, and unknown paths must retain their real `404` status.

### MTA-STS headers

GitHub Pages publishes `_headers` as an ordinary file and does not interpret it as server configuration. The file documents the intentional production values verified by the automated checks; keep Cloudflare aligned with it.

### Response Header Transform Rules - Response Headers

Create a Response Header Transform Rule named `mta-sts.guitard.ca (response headers)` matching:

```text
lower(http.host) eq "mta-sts.guitard.ca"
```

Configure it to:

- Remove `Access-Control-Allow-Origin`.
- Set `Cache-Control: no-store`.
- Set `Content-Security-Policy: default-src 'none'; script-src 'none'; script-src-attr 'none'; connect-src 'none'; style-src 'self'; img-src https://assets.guitard.ca; manifest-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`.
- Remove `Speculation-Rules`.
- Set `X-Robots-Tag: noindex, nofollow`.

Also disable **Cloudflare Web Analytics** for `mta-sts.guitard.ca`. MTA-STS is fetched by SMTP servers, not browsers, so the analytics beacon has no legitimate consumer. Removing it lets the CSP forbid all script sources.

Keep the existing shared security-header rule that supplies `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, HSTS, Permissions Policy, and the other zone-wide protections. Do not set the same response header in both rules.

The single hostname-wide rule intentionally applies `Cache-Control: no-store` to the policy, support files, redirects, and errors. MTA-STS clients use the policy's `max_age` field for protocol caching and must not use HTTP caching when retrieving an updated policy.

The policy endpoint does not require cross-origin browser access. MTA-STS clients fetch it directly over HTTPS.

### MX certificate probe

The live-validation script opens SMTP to every MX in the policy, negotiates STARTTLS, and requires a chain-verified certificate valid for the MX hostname with at least seven days remaining. This is the only check that observes what senders will actually experience during MTA-STS enforcement.

GitHub-hosted runners block outbound port 25 for anti-abuse reasons, so the daily scheduled workflow will emit a `skipped` warning rather than a failure for this check. Run `pnpm run validate:live` locally, from a Cloudflare Worker cron, or from any host with outbound SMTP to exercise the probe against production.

## 6. Preserve automated-client access

MTA-STS is fetched by automated mail servers rather than web browsers. Keep the Cloudflare Configuration Rule named **Automated Client Access**, matching:

```text
lower(http.host) eq "mta-sts.guitard.ca"
```

Disable Browser Integrity Check for matching requests so empty and non-browser user agents cannot be challenged. Browser Integrity Check remains enabled for the rest of the zone.

## 7. Configure repository security and automation

Under **Settings → Code security and analysis**:

1. Enable the dependency graph.
2. Enable Dependabot alerts and security updates.
3. Enable secret scanning and push protection when available.
4. Optionally enable CodeQL default setup for JavaScript.

Dependabot checks npm dependencies each weekday and pinned GitHub Actions weekly.
Automatic merging is limited to verified Dependabot npm dependency-only updates
after unprivileged validation succeeds. The policy rejects workflow, application,
agent-policy, install-script, configuration, dependency-source, major-version,
and mixed-author or unverified-commit changes. GitHub Actions updates require
explicit code review. The privileged follow-up checks out only trusted policy
code from `github.workflow_sha`, without persisted credentials; never check out
pull-request code or execute pull-request artifacts in that job.

Under repository **General** settings, use:

- Description: `MTA-STS policy and validation for guitard.ca.`
- Website: `https://mta-sts.guitard.ca/.well-known/mta-sts.txt`
- Suggested topics: `cloudflare`, `email-security`, `github-pages`, `mta-sts`

Issues may remain disabled because `SECURITY.md` provides a private reporting channel.

## 8. Merge and verify a deployment

1. Merge the pull request only after `Validate / validate` succeeds.
2. Confirm **Deploy production** validates the repository, packages the public artifact, deploys GitHub Pages, and validates the favicon package and policy service successfully.
3. Run **Actions → Validate live service → Run workflow** after a policy, routing, DNS, TLS, or Cloudflare change.
4. Confirm the workflow validates the production policy, DNS records, TLS reporting, certificate, redirects, security headers, non-browser user agents, static resources, custom `404` response, and MX STARTTLS certificates (where outbound port 25 is available).
5. When the policy changes, update the MTA-STS DNS `id` only after all production checks pass.

The scheduled live monitor runs daily at 10:23 UTC. GitHub may delay scheduled workflows during periods of high load, so the manual post-deployment check remains the primary release verification.

## 9. Rollback

If a deployment or policy change fails:

1. Revert the merge through a new signed pull request.
2. Wait for `Validate / validate` to succeed and merge the rollback.
3. Confirm **Deploy production** redeploys the reverted artifact from `main`.
4. Restore the previous Cloudflare rule or DNS record when the failure originated outside the repository.
5. Run the live-service workflow and review TLS reports after recovery.

Do not advance the MTA-STS DNS `id` until the restored policy is confirmed live.

## Verify automatic Git deployments

After a main-branch merge, confirm the Cloudflare Pages deployment was triggered
by `github:push` and publishes the matching main revision. A successful manually
started build proves artifact deployment, but does not verify the Git event
connection. The installed Cloudflare Workers and Pages app must include this
repository and production deployments must be enabled. Keep branch protections
and required validation in place when testing that connection.

Managed custom-domain certificate renewal is independent of Git push events;
Cloudflare renews the serving certificates even when no content is deployed.
