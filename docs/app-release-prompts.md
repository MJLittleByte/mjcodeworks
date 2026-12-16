# MJ Codeworks: app release prompts

Copy-paste prompts for an AI coding agent (OpenCode, Claude Code, Copilot agent…). They turn an app folder into a
Google Play production release, with its listing, Data safety answers and privacy policy on **mjcodeworks.org**.
Built from what went wrong and right with SG Car Buddy (Nov 2026).

| Prompt | Run it in | When |
|---|---|---|
| **A. Portfolio audit** | `~/Documents/repo/personal` (the folder holding every app) | Once, to see which apps are close to release |
| **B. Release one app** | The app's own folder | Once per app, then again for big updates |
| **C. Turn on ads** | The app's own folder | After the app is live and the AdMob app is approved |

Fill in the `{{…}}` placeholders before pasting. Everything the agent writes stays uncommitted until you say
"commit and push".

---

## A. Portfolio audit

```text
You are auditing the MJ Codeworks app portfolio for Google Play releases. Read only; change nothing.

Folders to scan (each may hold one or more apps): ~/Documents/repo/personal/{Games,Utilities,Platforms,Singapore apps,others}
Company website repo (privacy policies, app-ads.txt): ~/Documents/repo/personal/website/mjcodeworks
Already on Google Play production: SG Car Buddy (com.sgcarbuddy.app). Check the website repo for others.

For every app folder:
1. Identify the stack (Capacitor/React, Flutter, native Android, Expo, other), the application ID, version name and
   version code, target/min SDK, and whether it builds (run the project's typecheck/tests if cheap; do not run
   long builds).
2. Find what data leaves the device: every network call, SDK (ads, analytics, crash reporting, Firebase, Google
   Play services), permissions in the merged AndroidManifest, local storage, and any backend (Cloudflare Worker,
   Firebase, other). Note any API key that ships inside the app (must move to a backend).
3. Check release assets: launcher/adaptive icon, 512×512 Play icon, feature graphic 1024×500, phone screenshots,
   listing text, privacy policy page under website/mjcodeworks/site/apps/<slug>/privacy/, in-app privacy link.
4. Check release tooling: signed release bundle (AAB) build, upload keystore outside the repo, .gitignore for secrets,
   no personal or employer names, emails, machine paths or proxy settings in committed files.

Output one Markdown table (app | stack | app ID | version | data leaving device | assets ready | blockers | effort to
release: S/M/L) and, below it, a recommended release order with the 3 biggest blockers per app. Save it as
website/mjcodeworks/docs/portfolio-status.md. Do not change any other file.
```

---

## B. Release one app (listing, privacy policy, production readiness)

```text
Get this app ready for a Google Play PRODUCTION release under the developer "MJ Codeworks".
Work in small verified steps, show me what you changed, and do NOT commit or push until I say so.

APP
- Folder: {{app folder, e.g. ~/Documents/repo/personal/Utilities/speedometer & Odometer}}
- Display name on the phone: {{e.g. SpeedTick}}
- Play title idea (max 30 chars): {{e.g. SpeedTick: Speedometer & Trip}}
- Short description idea (max 80 chars): {{…}}
- Application ID (permanent once on Play): {{e.g. org.mjcodeworks.speedtick, or the existing one}}
- Website slug: {{e.g. speedtick}} → privacy URL https://mjcodeworks.org/apps/{{slug}}/privacy/
- Target audience: {{18+ / 13+ / all ages}}   Category: {{e.g. Maps & Navigation}}   Countries: {{e.g. Singapore}}
- Ads now: {{none / AdMob banner}}   Backend: {{none / Cloudflare Worker / Firebase}}

FIXED FACTS (use exactly)
- Developer: MJ Codeworks · website https://mjcodeworks.org · support email support@mjcodeworks.org
- Website repo: ~/Documents/repo/personal/website/mjcodeworks (plain HTML; see its README "Adding an app policy";
  copy the structure and tone of site/apps/sgcarbuddy/privacy/index.html; add a card in site/privacy/index.html and a
  <loc> in site/sitemap.xml; run node scripts/check-site.mjs)
- app-ads.txt lives at https://mjcodeworks.org/app-ads.txt (one file for all apps)
- Reference implementation: ~/Documents/repo/personal/Singapore apps/sgCarBuddy (docs/play-store/listing.md,
  mobile/scripts/check-release.mjs, create-keystore.sh, gradle.sh, store_assets.mjs, src/app/links.ts)

STEP 1: Understand the app (read before writing)
- Inventory every network call, SDK, permission (merged release manifest, not just the source manifest), stored
  data, notifications, background work, account/login, payments, and any API key in the client.
- Write the findings as a short "data map" table: data | where it goes | why | kept how long. Everything later
  (privacy policy, Data safety, permissions answers) must match this table and the code. Never claim what the
  code doesn't do; never omit what it does.
- STOP and ask me if: a secret key ships in the app, the app has login/accounts, collects health/financial/
  children's data, or uses background location. These change the release plan.

STEP 2: Privacy policy page (website repo)
- Create site/apps/{{slug}}/privacy/index.html: In-short box, who we are (MJ Codeworks), data on the phone,
  permissions (each with why), data sent over the internet (table per service), what our server keeps, ads
  (current state + planned AdMob section if ads may come), security, choices and rights (PDPA, 30-day reply,
  support@mjcodeworks.org), children, data sources/attribution, changes, contact. Effective date = today.
- Add the card + sitemap entry; run the site checker. Tell me the URL to verify after I push the website.

STEP 3: App-side links and hygiene
- One file for public links (privacy URL, support email, website), used by an About/Settings screen that shows
  "Privacy policy" and "Contact support". The in-app privacy link is required by Google Play.
- Remove any personal or employer names/emails, machine paths, proxy settings, debug endpoints from tracked files.
- Secrets only in gitignored env files or the backend; keystore and keystore.properties outside the repo/ignored.

STEP 4: Release build tooling
- Version: versionName (semver) + integer versionCode, one source of truth; versionCode must go up for every upload.
- Target SDK = current Google Play requirement (check developer.android.com; at least 35 as of 2026).
- Release signing with an UPLOAD key (create script, stored outside the repo, back-up reminder; Play App Signing
  holds the real key). Build an AAB with a JDK the toolchain needs (wrapper script that picks it, like gradle.sh).
- A release:check script that fails on: missing/invalid signing, non-https or unreachable backend, placeholder/test
  ads in a release build, privacy URL not returning 200 or not mentioning the application ID, versionCode not bumped.
- Build the signed AAB, verify the signature (jarsigner -verify), list the merged permissions, and confirm the bundle
  contains the production URLs and no test/debug values.
- R8/minify: leave off unless the app is large; if on, upload mapping.txt with each release.

STEP 5: Store listing (docs/play-store/)
- listing.md with: title (≤30), short description (≤80), full description (≤4000, plain text, honest, no "best/#1",
  no keyword stuffing, disclaimer if it uses government/third-party data), release notes, category, tags, contact
  email, website, privacy URL, countries, target audience, content-rating answers, ads yes/no, app access (login
  needed? give test credentials), and per-permission justifications. Count characters with code, not by eye.
- Data safety answers derived from the data map: collected vs shared vs exempt (processed only on device, user-
  initiated hand-off to another app, service providers acting for us), ephemeral or not, required or optional,
  purposes, encrypted in transit, account creation, deletion method. Location used only on the phone is NOT
  collected. If an ads/analytics SDK is present, declare what it collects (check Google's current SDK disclosure page).
- Advertising ID: "Yes" only if an ads/analytics SDK is in the release build (AD_ID permission in merged manifest).
- Graphics: icon-512.png (full-bleed square), feature-graphic-1024x500.png, 4–8 phone screenshots 1080×1920 with a
  short caption each, taken from a release-like build with realistic data (no test ads, no debug banners). Keep a
  script that regenerates them.

STEP 6: Release plan (write docs/play-store/release-checklist.md)
1. Play Console: create app (name, default language en-SG or en-GB, free), fill every App content form using
   listing.md, upload graphics.
2. Internal testing: upload AAB, add testers (email list), install via the opt-in link, smoke-test on a real phone
   (fresh install, deny/allow each permission, offline, dark mode, large text).
3. Personal developer accounts created after Nov 2023: closed test with ≥12 testers for 14 continuous days before
   production access. Note whether this applies.
4. Production: promote the same AAB (keep tracks on the same versionCode), staged rollout 20% → 100%.
5. After launch: watch Android vitals (crashes/ANRs), backend logs/quota, reviews; next versionCode for any fix.

DONE MEANS
- Tests/typecheck pass; signed AAB built and verified; listing.md + release-checklist.md + graphics ready;
  privacy page added in the website repo and its checker passes; a final summary listing every Play Console field to
  fill, in order, with the exact values to paste, and anything still needing me (keys, accounts, decisions).
```

---

## C. Turn on AdMob ads (after the app is live)

```text
Add Google AdMob ads to this app (already live on Google Play as {{application ID}}). Do not commit until I say so.

IDs (public, they ship in the app): App ID {{ca-app-pub-…~…}} · Banner unit {{ca-app-pub-…/…}} · Publisher {{pub-…}}

1. Integrate the official AdMob SDK for this stack (Capacitor: @capacitor-community/admob; Flutter:
   google_mobile_ads; native: play-services-ads) with Google UMP consent (EU/UK/CH) before any ad request.
2. Google's TEST ad unit IDs in every non-release build; real IDs only in release builds; the release check fails
   if a release build would use test IDs or a debug build real IDs.
3. Placement: anchored adaptive banner on main screens only, never covering content, navigation, maps attribution
   or system insets; reserve its height; collapse on no-fill. No interstitials unless I ask. Follow AdMob placement
   policies (no ads next to tappable controls that can cause accidental clicks).
4. Website repo (~/Documents/repo/personal/website/mjcodeworks): update site/app-ads.txt with
   "google.com, {{pub-…}}, DIRECT, f08c47fec0942fa0" (uncommented), and update this app's privacy policy: ads now
   shown, what the Google Mobile Ads SDK collects and shares, consent, how to reset/opt out of the advertising ID,
   new effective date. Run the site checker.
5. Bump versionCode/versionName, build and verify the AAB (merged manifest now has
   com.google.android.gms.permission.AD_ID).
6. Give me the Play Console changes to make in the same release: Ads = Yes; Advertising ID = Yes (Advertising or
   marketing); Data safety additions per Google's current "Google Mobile Ads SDK data disclosure" page (approximate
   location from IP, app interactions, diagnostics, device or other IDs: collected and shared, purposes advertising,
   analytics, fraud prevention); and to set the developer website to https://mjcodeworks.org so app-ads.txt is found.
7. Test plan: internal testing build shows TEST ads only on my devices (add them as AdMob test devices), consent
   form appears with an EU VPN/debug geography, no layout overlap on small phones and with large text.
```

---

## Lessons from SG Car Buddy (why the prompts say what they say)

| Lesson | Rule in the prompts |
|---|---|
| Making the GitHub repo private took the GitHub Pages privacy page down → Play rejected production ("HTTP 404") | Policies live on mjcodeworks.org; `release:check` fails if the privacy URL doesn't load |
| Play title limit is 30, short description 80 | Count characters with code |
| Location used only on the phone isn't "collected" | Data safety from a data map of the real code |
| No ads SDK → Advertising ID "No" | Check the merged release manifest for AD_ID |
| Shell had Java 17, Capacitor 8 needs 21 | Gradle wrapper script that picks the right JDK |
| Requests on Cloudflare Workers must never await another request's promise | (Backend apps) review shared in-flight caches/limiters before launch |
| Testers see "(Internal beta)" when the test track has the same or newer build | Keep tracks on the same versionCode; promote, don't rebuild |
