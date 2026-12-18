# KisanPulse – KCC Lending Prototype

An interactive prototype of a Kisan Credit Card (KCC) lending app for Indian agriculture, with two linked views:

- **Farmer app** (8 steps, English / हिंदी / தமிழ்): Aadhaar e-KYC, land record (Patta/Chitta) fetch, crop and KCC limit, liveness, geo-tag and credit checks, consent and PMFBY crop insurance, Key Fact Statement, Aadhaar eSign + e-stamp, and the active KCC.
- **Agri credit officer portal**: application review and sanction, farm trust score, KCC limit computation, scheme reporting, loan lifecycle and asset classification, plus portfolio and risk analytics (village risk map, weather stress test, crop exposure, repayment calendar, asset quality, end-use of drawals).

> **Demo only.** The lender (Kaveri Gramin Bank), people, land records, Scale of Finance, card rate and all branch figures are fictional or illustrative. No real data is collected or sent anywhere. OTP boxes accept any 6 digits.

## Run locally
Open `index.html` in any modern browser. No build step, no internet needed.

## Deploy on GitHub Pages
1. Create a new public repository on GitHub (e.g. `kisanpulse-kcc-prototype`).
2. Upload the **contents** of this folder (so `index.html` is at the repository root), or push with git:
   ```bash
   git init
   git add .
   git commit -m "KisanPulse KCC prototype"
   git branch -M main
   git remote add origin https://github.com/<your-username>/kisanpulse-kcc-prototype.git
   git push -u origin main
   ```
3. In the repository go to **Settings → Pages → Build and deployment**, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/kisanpulse-kcc-prototype/`.

## Suggested demo path
1. Keep the name **Murugan K** and survey **142/4B** → all checks pass and the KCC is auto-sanctioned.
2. Try survey **210/1** with **Sugarcane** → bureau, duplicate-loan and collateral flags; sanction it from **Bank Portal → Application review**.
3. In **Portfolio & risk analytics**, click **Dry-spell alert** or **Excess-rain alert**, then **State notifies calamity**, and watch the village risk map, stress test and farmer app update.

## Project structure
```
index.html                 the whole app (HTML + JavaScript)
assets/css/tailwind.css    pre-built Tailwind CSS v3
assets/css/fonts.css       @font-face rules
assets/fonts/*.woff2       Inter, Noto Sans Devanagari, Noto Sans Tamil
.nojekyll                  tells GitHub Pages to serve files as-is
```

## Credits and licences
- Tailwind CSS v3 – MIT License (see `THIRD_PARTY_NOTICES.md`)
- Inter, Noto Sans Devanagari, Noto Sans Tamil (via Fontsource) – SIL Open Font License 1.1 (`assets/fonts/OFL-LICENSE.txt`)
