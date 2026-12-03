# Maxivs Studio — Developer Hub & Privacy Policies

Official static developer hub, per-app bilingual (`TR` / `EN`) privacy policies, and `app-ads.txt` verification file for **Maxivs Studio**.

## Contents

- `index.html` — Maxivs Studio bilingual (`TR` default / `EN` toggle) developer hub showcasing **FinHabit** (`com.finhabit.app`) and **MaxiCV** (`com.maxivsstudio.maxicv`).
- `privacy/finhabit.html` — Bilingual Google Play–compliant privacy policy for **FinHabit**.
- `privacy/maxicv.html` — Bilingual Google Play & Apple App Store–compliant privacy policy for **MaxiCV**.
- `app-ads.txt` — Authorized seller declaration for Google AdMob publisher `pub-7935293709630103`.
- `styles.css` — Responsive dark-navy & slate studio stylesheet.

---

## 1. Push to GitHub (`https://github.com/mverdil-ux/mverdil-ux.github.io`)

1. Create a new **public** repository named **`mverdil-ux.github.io`** under the `mverdil-ux` GitHub account (do **not** initialize with a README or license since this folder already has an initial commit and `origin` remote configured).
2. Push the `main` branch from inside `maxivs-studio/`:

```bash
cd maxivs-studio
git push -u origin main
```

---

## 2. Verify GitHub Pages (`https://mverdil-ux.github.io/`)

1. Open `https://github.com/mverdil-ux/mverdil-ux.github.io/settings/pages` (GitHub automatically enables Pages for `<username>.github.io` repos on `main` / `/ (root)`).
2. Wait ~1–2 minutes for deployment. Your site and `app-ads.txt` will be live at the domain root:
   - `https://mverdil-ux.github.io/`
   - `https://mverdil-ux.github.io/app-ads.txt`

---

## 3. Configure Google Play Console & App Store Connect

### Developer Website (Play Console → Developer account / Store settings)
- **Developer Website:** `https://mverdil-ux.github.io/` *(matches `app-ads.txt` root domain automatically)*
- **Developer Support Email:** `mverdil@gmail.com`

### Per-App Privacy Policy URLs (Play Console → App content → Privacy policy)
- **FinHabit (`com.finhabit.app`):**
  `https://mverdil-ux.github.io/privacy/finhabit.html`
- **MaxiCV (`com.maxivsstudio.maxicv`):**
  `https://mverdil-ux.github.io/privacy/maxicv.html`

> Tip: Append `?lang=en` (for example `.../privacy/maxicv.html?lang=en`) if you want a reviewer link to open directly in English, or leave the base URL for the default Turkish view with the `TR | EN` switcher.

---

## 4. Important Note on AdMob `app-ads.txt` Domain Requirements

Google AdMob crawls `app-ads.txt` **strictly at the root of the Developer Website domain** listed in Google Play / App Store:

- If your Play Store Developer Website is a **project subpath** (`https://mverdil-ux.github.io/maxivs-studio/`), AdMob still looks for:
  `https://mverdil-ux.github.io/app-ads.txt`
  — **NOT** `https://mverdil-ux.github.io/maxivs-studio/app-ads.txt`.

### Recommended Ways to Ensure AdMob Verification Passes

1. **Option A — User Root GitHub Pages Repository (`mverdil-ux.github.io`) [Recommended if using `github.io`]:**
   - Create a public repository named **`mverdil-ux.github.io`** and enable GitHub Pages on its `main` branch root.
   - Place `app-ads.txt` (containing `google.com, pub-7935293709630103, DIRECT, f08c47fec0942fa0`) at the root of `mverdil-ux.github.io` so it resolves at:
     `https://mverdil-ux.github.io/app-ads.txt`
   - Optionally also host this `maxivs-studio` hub directly in `mverdil-ux.github.io` (or redirect from `mverdil-ux.github.io/index.html` to `https://mverdil-ux.github.io/maxivs-studio/`), while keeping `app-ads.txt` at the root.

2. **Option B — Custom Domain on `maxivs-studio`:**
   - Attach a custom domain (e.g., `maxivsstudio.com`) to this repository in **Settings → Pages → Custom domain**.
   - GitHub Pages will then serve `app-ads.txt` directly at `https://<your-custom-domain>/app-ads.txt`, matching the Developer Website root domain automatically.
