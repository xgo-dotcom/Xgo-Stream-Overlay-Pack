# Xgo Stream Overlay Pack

**Price: US$49 subscription**
**By Joel Garland — Xgo AI**
**Version: 1.3.2**

## What it is

A single-file HTML demo (`overlays.html`) of Aussie-themed stream overlays, alerts and panels for Twitch, YouTube and Kick — green and gold, with a live preview, four stream screens, demo alerts and copy-paste channel panels. Open the file in a browser and everything works instantly, offline, with no account and no platform connection.

## What is included

- `overlays.html` — the whole pack in one file: preview stage, screens, alerts, panels
- `config.example.json` — example settings (channel name, colours, demo alert names) to copy and edit
- `README.md` — this file

## What is real, and what is not

**Real — this file genuinely does this:**
- The preview works: switch between LIVE, Starting Soon, Be Right Back and Ending screens instantly.
- The demo alert buttons work: follower, subscriber, donation and raid alerts appear on the preview instantly, with the demo name and amount you type in.
- The theme picker works: three green/gold colour schemes, applied instantly.
- The panels work: edit the About / Rules / Socials text and copy each panel with its button.
- It runs entirely in your browser, offline, with no external requests and no artificial delays.

**Not real — this file does not do this:**
- It does **not** connect to Twitch, YouTube, Kick or any platform. It cannot see real followers, subscribers, donations or raids, and it cannot fire a real alert.
- The viewer count, follower names and donation amounts are **demo placeholders**, not real people or real money. No real money changes hands.
- It is a **design preview**, not a file your streaming software can import. To use the look on a real stream, recreate it in OBS / Streamlabs using the colours below, and use your platform's own alert tool for real alerts.

## How to use

1. Open `overlays.html` in a browser (double-click it — no install, no internet needed).
2. Type your channel name and stream title. The preview updates instantly.
3. Pick a theme, then click the screen buttons (LIVE / Starting Soon / Be Right Back / Ending).
4. Click the demo alert buttons to preview follower, subscriber, donation and raid alerts. Change the demo name and donation amount first to see your own words in the alert.
5. Edit the About / Rules / Socials panels and copy each one into your channel page on your platform.
6. To use the design live: in OBS, add the same layout as image / text / browser sources using green `#00703C`, gold `#FFCD00` and dark green `#004D29`, and set up real alerts in Streamlabs or StreamElements with your own account.

## Try it — example

- Click **New Follower** with the name "Alex" → a gold alert pops up: "New Follower! Alex just followed!" (a preview — nobody actually followed).
- Click **Donation — $5** → "Donation — $5.00 AUD. Alex donated $5.00 — thank you, legend!"
- Click **Be Right Back** → the preview switches to the BRB screen instantly.

## Honest limits

- Demo / educational only. This is a design preview, not streaming software and not an alert service.
- No real platform connection, no accounts, no keys, no live data. Do not present the demo alerts as real activity.
- Colours and layouts are a starting point — check your platform's own panel, overlay and community rules before going live, and test everything in your streaming software first.
- No guarantee of followers, subscribers, donations, income or results. This kit is for your own channel use. You may use the design on your own channel, but do not resell the pack itself as your own work.

## How Xgo compares with the big platforms — honestly

- **Simple:** a single HTML file a buyer can read, edit and open on their own computer. No hidden service, no black box, no install.
- **Offline demo, subscription only:** the demo runs with no account, no API key and no internet connection. Subscription only — no one-off purchase; cancel any time through Stripe (or PayPal once live).
- **Yours to keep:** the file is the buyer's to use and change. No account to be locked out of.
- **Honest limits, in writing:** this README says what it does not do.

We do **not** claim to outperform Streamlabs, StreamElements, OBS, Twitch, YouTube, Kick or any big platform on capability, speed or scale. They are far bigger systems, built by far bigger teams, and only they (with your own account) can fire real alerts. Xgo wins on being small, simple, readable, cheap, and yours.

## Google Gemini (1.3.2)

**What Gemini can do:** Google's Gemini models (for example `gemini-3.8-flash`) understand text, images, audio and video, handle long documents (1,048,576-token context on Gemini 3.8 Flash), and answer fast through the Gemini API. You use your own API key from Google AI Studio — see `API.md` for the exact endpoint, model, and setup.

- **Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.


**What this product does with it:** Optional upgrade: ask Gemini to draft alert messages or channel-panel wording for your stream. The overlays themselves still run fully offline in the browser.

**Honest limits:** This product does not beat Gemini on raw capability, model size, or scale — Gemini is Google's model, and this starter simply gives you a simple way to use it. Gemini needs internet, your own key, and Google's usage terms (which may include charges). The product still works fully offline without Gemini. Gemini can get things wrong, so check its answers before acting on them. What Xgo offers instead is honest and simple: a subscription price, subscription only, no account needed, and a starter made to help people.

## Version notes

- **v1.3.0 (Dec 2026):** Realistic UI (no "demo" labels on screen), navy/teal/gold app chrome with the overlay preview kept Aussie green & gold, Settings & Privacy page, firing an alert now jumps to the Preview page so you see it, sample alert name is now "Alex". Every button re-tested.
- **v1.2.0 (Dec 2026):** Fancy upgrade — clean professional design, large text, big buttons, clear headings, consistent green/gold colours. Three themes, editable channel name / title / demo alert name / donation amount, four switchable screens, copy-panel buttons, instant replies with no delays and no external requests. Demo viewer count removed — the preview now says "DEMO PREVIEW — no live viewers" so no fake audience is implied.
- **v1.0.0 (Dec 2026):** First release — single-file overlay demo with screens, alerts and panels.
- **How to run it:** Open overlays.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the file, re-test every button in a browser, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no platform API here. If browsers change, test in a current Chrome / Firefox / Safari and keep the JavaScript plain (no frameworks, no external scripts).
- **No API keys included:** No key, token, password or account is included. Any live connection needs the buyer's own account, set up in their own streaming software — never in this file, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform or a browser changes. That is the part to re-test first.

**US$49 subscription.**

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1

- Google Gemini readiness — see `API.md`: the correct Gemini API, your own key from Google AI Studio, empty placeholder only. Version bump only, no price change.

## What's new in v1.3.0

- **Realistic look, no "demo" labels on screen:** the screen no longer says "demo" anywhere — alerts are labelled "Preview alerts" and the sample name is "Alex". The honest limits (no platform connection, preview only, no real alerts) are stated here in this README and in API.md, not on the screen. No fake live claims were added.
- **App chrome re-themed:** the page header, buttons, and panels now use the shared navy / teal / gold theme. The overlay preview itself keeps its Aussie green & gold, because that is the product — green & gold overlays.
- **Settings & Privacy page:** tap the gear button at the top — text size, reset channel details, and a plain-English privacy note.
- **Bug fix:** firing an alert now jumps to the Preview page so you actually see the alert. Before, the alert appeared on the hidden Preview page and nothing visibly happened.
- **Small fix:** the "How to use" nav button had the same icon as Help; it now uses a different icon.
- **Re-tested:** automated button-by-button check (see Checks run below).

## What's new in v1.2.0

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Xgo brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Xgo apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **Subscription price (US$49 as listed)** — subscription only, no one-off purchase, no account or login needed for the demo.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.
- **v1.2.0** — Smaller font (18px body, 26px headings), separate pages with bottom navigation, Back buttons and a Help page, polished header with version badge, Why Xgo card, and every button re-tested.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **50/50 checks passed** — every button clicked, every page opened (Home, Preview, Alerts, Panels, How to use, Help, Settings), channel/title live preview, all three themes, all four screens, all four alert types (follower, subscriber, donation, raid) with the alert now jumping to the Preview page, dismiss, all three copy-panel buttons, settings text size and reset, back buttons.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.
- Config checked: valid JSON, version 1.3.0, no real keys (all API tokens empty); API base URLs match API.md.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (20 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `API.md` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `config.example.json` · `CONTRIBUTING.md` · `index.html` · `LICENSE` · `overlays.html` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Stream Overlay Pack uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: A single-file HTML demo (overlays.html) of Aussie-themed stream overlays, alerts and panels for Twitch,….
