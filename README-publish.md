# Shaniz Tech Ltd — website pack

## What's in this folder

```
index.html                            the entire website (one file, no build step)
assets/logo-mark.svg                  the "S" mark, vector, navy — for print/large use
assets/logo-mark-white.svg            same mark reversed, for dark backgrounds
assets/logo-lockup.png                horizontal logo — email signature, decks, letterheads
assets/logo-lockup-white.png          same on navy
assets/icon-32.png                    browser tab icon
assets/icon-180.png                   iPhone home-screen icon
assets/icon-512.png                   large app icon / schema.org logo
assets/linkedin-cover-1128x191.png    LinkedIn Company Page banner
assets/social-card-1200x630.png       preview image when the site is shared in a message
linkedin-logo-400.png                 LinkedIn Company Page logo (navy)
linkedin-logo-alt-400.png             same in reverse (navy on white)
```

Company details are already filled in: company number 17390368, registered office
8 Crescent Range, Manchester M14 5RW. Nothing is left as a placeholder.

---

## Brand reference

| Use | Colour | Hex |
|---|---|---|
| Primary / text | Deep navy | `#10314F` |
| Accent / nodes | Aqua | `#21B7A6` |
| Accent on dark | Light aqua | `#3ED0BE` |
| Background | Soft paper | `#EEF1F0` |

Typefaces: **Bricolage Grotesque** (headings), **Source Serif 4** (body),
**IBM Plex Mono** (labels). All free, loaded from Google Fonts by the page itself.

---

## STEP 1 — Get the files onto GitHub (10 minutes)

GitHub stores the files; Cloudflare will serve them. Both free, forever, no card needed.

1. Go to `github.com` and create an account if you don't have one.
2. Click **+** (top right) → **New repository**.
3. Name it `shaniztech-site`. Set it to **Public**. Don't tick "Add a README".
   Click **Create repository**.
4. On the empty repo page click **uploading an existing file**.
5. Drag in `index.html`, the whole `assets` folder, `linkedin-logo-400.png` and
   `linkedin-logo-alt-400.png`. Wait for them to finish uploading.
6. At the bottom, click **Commit changes**.

You should now see `index.html` and `assets/` listed in the repository.

---

## STEP 2 — Deploy it on Cloudflare Pages (10 minutes)

1. Go to `dash.cloudflare.com` → **Sign up** (free plan).
2. In the left sidebar: **Workers & Pages** → **Create** → **Pages** tab →
   **Connect to Git**.
3. Authorise GitHub, pick `shaniztech-site`, click **Begin setup**.
4. Build settings — this is the part people get wrong:
   - Framework preset: **None**
   - Build command: **leave completely blank**
   - Build output directory: **/**
5. Click **Save and Deploy**. It takes about a minute.

You'll get a live URL like `shaniztech-site.pages.dev`. Open it and check the site
works before going further.

---

## STEP 3 — Point shaniztech.co.uk at it

⚠️ **Read this before you touch DNS.** If your Microsoft 365 email is already
working on this domain, changing nameservers will break it unless you copy the
records across. Log into your domain registrar, go to the DNS records page, and
screenshot or write down **every** record — especially anything of type MX, TXT
and CNAME (`autodiscover`). You will re-enter these in step 5.

1. In Cloudflare: **Websites** → **Add a site** → type `shaniztech.co.uk` →
   choose the **Free** plan.
2. Cloudflare scans your existing DNS and shows you what it found. Check the list
   against your screenshot. Anything missing, add it now with **Add record**.
3. Cloudflare gives you two nameservers, e.g. `xxx.ns.cloudflare.com`.
4. Log into wherever you bought the domain (the £0.99 registrar), find
   **Nameservers** / **DNS settings**, choose "custom nameservers", delete what's
   there and paste Cloudflare's two. Save.
5. Wait. Usually 20–60 minutes, occasionally up to 24 hours. Cloudflare emails you
   when the domain is active.
6. Back in **Workers & Pages** → your project → **Custom domains** →
   **Set up a domain** → enter `shaniztech.co.uk`. Add `www.shaniztech.co.uk` too.

HTTPS is issued automatically. There is no monthly cost.

---

## STEP 4 — Microsoft 365 and the Partners@ mailbox

1. `microsoft.com/microsoft-365/business` → **Microsoft 365 Business Basic**
   (roughly £5 per user per month; Basic is enough — it's email plus the web apps).
2. During setup choose **use a domain you already own** and enter
   `shaniztech.co.uk`.
3. Microsoft gives you a list of DNS records to add: a TXT record to prove you own
   the domain, an MX record for mail, a CNAME for `autodiscover`, and an SPF TXT
   record. Add every one of them in **Cloudflare → DNS → Records**.
   - For the MX record, set the proxy toggle to **DNS only** (grey cloud, not orange).
   - Copy the values exactly. A single wrong character means mail silently fails.
4. Create the mailbox. `Partners@shaniztech.co.uk` is best set up as a **shared
   mailbox** (Microsoft 365 admin centre → Teams & groups → Shared mailboxes) —
   shared mailboxes are free, so you don't pay for a second licence, and both of
   you can read and send from it.
5. Send a test email from an outside account and confirm it arrives.

Afterwards, add SPF, DKIM and DMARC records. Microsoft's admin centre walks you
through it. This matters more than it sounds: without them your cold outreach to
NHS trusts lands in junk, and NHS mail filtering is strict.

---

## STEP 5 — LinkedIn Company Page

1. Open `linkedin.com/company/shaniz-tech-ltd/` while signed in as an admin →
   **Edit page**.
2. **Logo**: upload `linkedin-logo-400.png`.
3. **Cover image**: upload `assets/linkedin-cover-1128x191.png`.
4. **Website**: `https://shaniztech.co.uk`
5. **Tagline**: Custom software, consultancy and digital transformation.
6. **Industry**: IT Services and IT Consulting. **Company size**: 2–10 employees.
   **Type**: Privately held. **Founded**: 2026.
7. **Location**: add 8 Crescent Range, Manchester M14 5RW.
8. On your personal profile, add Shaniz Tech Ltd as current experience with the
   title Chief Operating Officer, and select the company page so the logo appears.

Everything then points in a circle: site → LinkedIn → site, same logo, same wording.

---

## Keeping it up to date

Near the bottom of `index.html`:

```js
const LAST_UPDATED = "August 2026";
```

Change that line whenever you edit anything. It feeds the hero panel and the footer
at once, so they can never disagree.

To edit the live site: open the repository on GitHub, click `index.html`, click the
pencil icon, make the change, click **Commit changes**. Cloudflare redeploys in
about 30 seconds.

---

## Before you approach NHS organisations

Three things NHS buyers check early, in roughly this order:

1. **Cyber Essentials** — near-mandatory for NHS suppliers. Roughly £300–£500 for
   the basic self-assessed certification. Do this before any serious conversation.
2. **DSPT** (Data Security and Protection Toolkit) — required if you'll handle
   patient data. Free, self-assessed, but takes real effort.
3. **A privacy policy on the website.** Not there yet. You need one before you
   collect anyone's data, including via email enquiries. Ask and I'll write it.

Also worth doing early: register on **Find a Tender** and the **Atamis** portal used
by NHS England, so you can see opportunities rather than hearing about them late.
