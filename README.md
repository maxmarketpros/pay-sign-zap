# pay-sign-zap

Standalone, single-page **Pay & Sign / Create Task** form — a dedicated micro-site
that exists purely so it can drive an **instant (non-polling) Zap**, separate from
the main marketing site.

It is a plain static `index.html` (no framework, no build step). Netlify serves it
from the repo root and auto-detects the form at deploy time.

## Why this exists

The same form on the main site (`maxmarketpros` Next.js site) feeds a Zap using
Netlify's **"New Form Submission"** trigger, which is a **polling** trigger and
occasionally skips submissions (no error, just never fires). This site is wired to
an **instant Outgoing Webhook → Zapier Catch Hook** so every submission fires the
Zap immediately and reliably.

The form **name** (`pay-sign-create-task`) and every **field name** are identical to
the main-site form, so a duplicated Zap maps cleanly to the same field labels.

## Fields sent (Netlify field name → human label)

| Field name | Label in Zapier |
|---|---|
| `company-name` | Company Name |
| `year-established` | Year Established |
| `owner-contact` | Owner Contact |
| `business-phone` | Business Phone |
| `contact-phone` | Contact Phone |
| `email` | Email |
| `address` | Address |
| `city` / `state` / `zip` | City / State / Zip |
| `website` | Website |
| `services` | Services |
| `plan-selected` | Plan Selected |
| `tasks-necessary` | Tasks Necessary (comma-joined string) |
| `commitment-months` | Commitment Months (`6` / `12` / `24`) |
| `closer` / `opener` | Closer / Opener |
| `setup-fee` / `monthly-fee` | Setup Fee / Monthly Fee |
| `todays-total` | Todays Total (auto-calc, `setup + monthly`) |
| `todays-day-of-month` | Todays Day Of Month |
| `commitment-total` | Commitment Total (auto-calc, `setup + monthly × months`) |
| `payment-authorized` | Payment Authorized (`Yes` / `No`) |

### Plan-based task rules (same as main site)
- **StarterMark** → "Social Media Campaign" and "Maps & Directories" disabled.
- **LocalMark** → "Social Media Campaign" disabled (Directories allowed).
- **"Google Ads"** task → only shown for **ServicePro** and **Signature**.
- Switching plans auto-unchecks any task the new plan doesn't allow.

## Setup (one time)

### 1. Deploy on Netlify
1. Netlify → **Add new site → Import from Git** → pick `maxmarketpros/pay-sign-zap`.
2. No build command. Publish directory = `.` (already set in `netlify.toml`).
3. Deploy. After it builds, **Forms** should list `pay-sign-create-task`.
   - If it doesn't appear: Site config → **Forms → Enable form detection**, then redeploy,
     and submit once.

### 2. Create the instant Zap
1. In Zapier, **duplicate** your existing "PAY SIGN" Zap.
2. On the copy, change **Step 1's trigger** to **Webhooks by Zapier → Catch Hook**.
   Copy the **Custom Webhook URL** it gives you.
3. In Netlify (this new site): **Forms → Settings & usage → Form notifications →
   Add notification → Outgoing webhook**
   - Event: **New form submission**
   - Form: **pay-sign-create-task**
   - URL: the Catch Hook URL from step 2 → **Save**.
4. Submit one test on the live site → in Zapier hit **Test trigger** (it catches it).
5. Re-pick the fields in **Step 2 (Zendesk Sell)** and **Step 3 (Zoho Sign)** from the
   new sample — same labels, one-time remap.
6. **Publish** the Zap. Turn the old polling Zap **off** once you've confirmed the new
   one runs.

## Local preview

Just open `index.html` in a browser. (Form submission only works once deployed on
Netlify, since it POSTs to Netlify's form backend.)
