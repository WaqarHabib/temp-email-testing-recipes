# temp-email-testing-recipes

Recipes for exercising signup, verification and password-reset flows in CI against **real inboxes** instead of a mocked mail transport.

- [Why not mock the mail layer](#why-not-mock-the-mail-layer)
- [Recipe 1, Playwright: full signup + verification](#recipe-1--playwright-full-signup--verification)
- [Recipe 2, polling with a timeout budget](#recipe-2--polling-with-a-timeout-budget)
- [Recipe 3, one inbox per test, no cross-talk](#recipe-3--one-inbox-per-test-no-cross-talk)
- [Recipe 4, password reset and token expiry](#recipe-4--password-reset-and-token-expiry)
- [Recipe 5, GitHub Actions wiring](#recipe-5--github-actions-wiring)
- [Failure modes worth asserting](#failure-modes-worth-asserting)
- [What not to use this for](#what-not-to-use-this-for)

## Why not mock the mail layer

Mocking the transport is the default and it hides exactly the class of bug that hurts most in production.

When you stub the mailer and assert `sendMail` was called with the right template ID, you have tested your own intent. You have not tested:

- **template rendering**, a broken variable renders `Hello {{firstName}}` to a real user
- **link construction**, wrong base URL in staging, missing token param, double-encoded query string
- **provider-side rewriting**, many ESPs rewrite links for click tracking; that rewrite can break a token
- **HTML that only some clients render**, a verification button that isn't a link in plain-text fallback
- **timing**, tokens that expire before delivery completes under load
- **deliverability regressions**, SPF/DKIM/DMARC breakage after a DNS change

All of those pass a mocked test and fail a customer. The fix is a real inbox in the loop, which used to mean a shared team Gmail and a lot of flakiness. Disposable inboxes make it deterministic: a fresh address per test, an API to read it, and no state carried between runs.

Recipes below use a [disposable inbox API](https://temppostal.com/temporary-email-api) as the mail sink. The shapes are provider-agnostic, swap the two helper functions and the rest stands.

## Recipe 1, Playwright: full signup + verification

```ts
// tests/e2e/signup.spec.ts
import { test, expect } from '@playwright/test'
import { createInbox, waitForMessage } from './helpers/inbox'

test('new user can sign up and verify', async ({ page }) => {
  const inbox = await createInbox()            // { address, id }

  await page.goto('/auth/signup')
  await page.getByLabel('Email').fill(inbox.address)
  await page.getByLabel('Password').fill('Correct-Horse-9!')
  await page.getByRole('button', { name: 'Create account' }).click()

  await expect(page.getByText('Check your email')).toBeVisible()

  const msg = await waitForMessage(inbox.id, {
    subjectMatch: /verify/i,
    timeoutMs: 30_000,
  })

  // Assert the email itself, not just that one arrived.
  expect(msg.from).toBe('noreply@example.com')
  expect(msg.html).not.toContain('{{')          // unrendered template variable
  expect(msg.html).toContain('Verify your email')

  const link = /https?:\/\/[^"'\s]+\/verify\?[^"'\s]+/.exec(msg.html)?.[0]
  expect(link, 'verification link present').toBeTruthy()

  await page.goto(link!)
  await expect(page.getByText('Email confirmed')).toBeVisible()
})
```

The two assertions people forget: **who it came from** and **that no template variable leaked**. Both are cheap and both catch real incidents.

## Recipe 2, polling with a timeout budget

Don't `sleep`. Poll with backoff, and fail with a message that tells you which half broke.

```ts
// tests/e2e/helpers/inbox.ts
const BASE = process.env.INBOX_API_BASE!
const KEY  = process.env.INBOX_API_KEY!

export async function createInbox() {
  const r = await fetch(`${BASE}/inboxes`, {
    method: 'POST',
    headers: { authorization: `Bearer ${KEY}` },
  })
  if (!r.ok) throw new Error(`createInbox failed: ${r.status}`)
  return r.json() as Promise<{ address: string; id: string }>
}

export async function waitForMessage(
  inboxId: string,
  opts: { subjectMatch?: RegExp; timeoutMs?: number } = {},
) {
  const deadline = Date.now() + (opts.timeoutMs ?? 30_000)
  let delay = 500
  let seen = 0

  while (Date.now() < deadline) {
    const r = await fetch(`${BASE}/inboxes/${inboxId}/messages`, {
      headers: { authorization: `Bearer ${KEY}` },
    })
    if (r.ok) {
      const { messages } = await r.json()
      seen = messages.length
      const hit = opts.subjectMatch
        ? messages.find((m: any) => opts.subjectMatch!.test(m.subject))
        : messages[0]
      if (hit) return hit
    }
    await new Promise((res) => setTimeout(res, delay))
    delay = Math.min(delay * 1.5, 3_000)
  }

  throw new Error(
    `No matching message in ${opts.timeoutMs ?? 30_000}ms ` +
    `(inbox had ${seen} message(s)), check sender config or subject pattern`,
  )
}
```

`seen` in the error message is the difference between "our app never sent" and "our regex is wrong". That one field saves an afternoon per incident.

## Recipe 3, one inbox per test, no cross-talk

Shared inboxes are the main source of flake in mail-dependent suites: test A reads test B's verification mail and both pass for the wrong reason, or one fails intermittently under parallelism.

```ts
// Playwright fixture: fresh inbox per test, teardown after.
import { test as base } from '@playwright/test'
import { createInbox, deleteInbox } from './helpers/inbox'

export const test = base.extend<{ inbox: { address: string; id: string } }>({
  inbox: async ({}, use) => {
    const inbox = await createInbox()
    await use(inbox)
    await deleteInbox(inbox.id).catch(() => {})
  },
})
```

Rules that keep this honest:

1. One inbox per test, never per suite.
2. Never assert on `messages[0]` without a subject or recipient filter.
3. Tear down explicitly; rely on provider expiry only as a backstop.

## Recipe 4, password reset and token expiry

Reset flows have a second dimension worth testing: the token must work once, and stop working.

```ts
test('reset token is single-use', async ({ page, inbox }) => {
  await requestReset(page, inbox.address)
  const msg = await waitForMessage(inbox.id, { subjectMatch: /reset/i })
  const link = extractLink(msg.html)

  await page.goto(link)
  await setNewPassword(page, 'Rotated-Password-1!')
  await expect(page.getByText('Password updated')).toBeVisible()

  // Replay the same link.
  await page.goto(link)
  await expect(page.getByText(/link (has expired|is no longer valid)/i)).toBeVisible()
})
```

If you can, also run an expiry test with a clock override rather than a real wait, asserting the *message* for expiry copy is much cheaper than sleeping for an hour.

## Recipe 5, GitHub Actions wiring

```yaml
name: e2e
on: [push, pull_request]

jobs:
  e2e:
    runs-on: ubuntu-latest
    env:
      INBOX_API_BASE: ${{ secrets.INBOX_API_BASE }}
      INBOX_API_KEY:  ${{ secrets.INBOX_API_KEY }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run build
      - run: npx playwright test --reporter=github
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

Keep the API key in secrets, never in the repo. If your suite runs on forks, gate mail-dependent tests behind `if: github.event.pull_request.head.repo.full_name == github.repository` so untrusted PRs can't consume your quota.

## Failure modes worth asserting

| Failure | Assertion that catches it |
|---|---|
| Unrendered template variable | `expect(html).not.toContain('{{')` |
| Wrong environment base URL | link matches `new RegExp(process.env.BASE_URL)` |
| Missing or malformed token | link's query has the expected param and length |
| Sender misconfiguration | `expect(msg.from).toBe(...)` |
| Plain-text fallback broken | `expect(msg.text).toContain('http')` |
| Token replay accepted | second visit shows expiry copy |
| Delivery latency regression | fail if first message takes > 10s |

That last row is a quiet win: track it over time and you'll see ESP degradation before your users report it.

More context on structuring a suite this way, inbox lifecycle, parallelism limits, keeping synthetic traffic off your production sender reputation, is written up under [QA automation with throwaway inboxes](https://temppostal.com/use-cases/temporary-email-for-qa-automation).

## What not to use this for

- **Not for accounts you need to recover.** When an inbox expires, so does the password reset. Test fixtures only.
- **Not for load testing your ESP.** You'll trip rate limits on both sides and learn nothing useful.
- **Not for bypassing signup limits on third-party services.** That's a terms violation, not a testing technique.
- **Not for anything confidential.** Treat a disposable inbox as readable by the operator. Never route production secrets, real customer data, or live credentials through one.

## Notes

Maintained by the team behind [Temp Postal](https://temppostal.com), declared interest. The recipes are written against a generic REST shape on purpose; the helper functions are the only provider-specific surface, so point them at whatever inbox service your CI already trusts.

MIT licensed. PRs welcome, especially recipes for Cypress, Vitest + Testcontainers, and mobile (Detox/Maestro) suites.
