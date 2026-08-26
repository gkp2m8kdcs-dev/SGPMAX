# SGPMAX Web Pages

This directory hosts the public-facing web pages required by the App Store
submission for **SGPMAX**:

| File | Used as |
| --- | --- |
| `index.html` | Marketing / product landing page (optional, but linked from the policy/terms pages) |
| `privacy.html` | **Privacy Policy URL** (required by App Store Connect) |
| `support.html` | **Support URL** (required by App Store Connect) |
| `terms.html` | **Terms of Use / EULA URL** (required if you ship an EULA link) |

These pages are static HTML and intentionally framework-free so they can be
hosted anywhere (GitHub Pages, Firebase Hosting, Netlify, a plain nginx box…).

---

## Deploy on GitHub Pages (recommended — free, HTTPS by default)

1. Push this directory's contents to a **public** GitHub repository, e.g.
   `https://github.com/<your-github-username>/sgpmax-web`.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, pick **Deploy from a branch**.
4. Branch: `main` (or `master`) · Folder: `/ (root)`.
5. Save. Within ~30 seconds GitHub publishes the site at:

   ```
   https://<your-github-username>.github.io/sgpmax-web/
   ```

6. Verify in a browser. The landing page should load at the root URL and the
   three policy / support / terms pages at their relative paths:

   ```
   https://<your-github-username>.github.io/sgpmax-web/privacy.html
   https://<your-github-username>.github.io/sgpmax-web/support.html
   https://<your-github-username>.github.io/sgpmax-web/terms.html
   ```

7. Copy those three URLs into **App Store Connect → App Information**:
   - Privacy Policy URL → `.../privacy.html`
   - Support URL       → `.../support.html`
   - (optional)        → `.../terms.html`

### Use a custom domain (optional)

If you own e.g. `sgpmax.app`, drop a `CNAME` file containing only the
domain name into the repo root:

```
sgpmax.app
```

Then add a DNS CNAME record pointing `sgpmax.app` to
`<your-github-username>.github.io`. GitHub will issue a Let's Encrypt cert
automatically, so the URLs will be served over HTTPS.

### Why a `.nojekyll` file is included

GitHub Pages runs Jekyll by default, which ignores files starting with `_`
and can munge folder names. The included `.nojekyll` file disables Jekyll so
the pages are served exactly as authored. You don't need to touch it.

---

## Updating copy

Edit the `.html` files directly and `git push`. GitHub Pages redeploys on
every push to the configured branch, typically within 30 seconds. App Store
reviewers will pick up the new copy the next time they load the URL — Apple
does not cache these pages for more than a few minutes.

---

## File overview

- `index.html` — public landing page describing the product.
- `privacy.html` — full privacy policy. Mirrors the in-app copy in
  `PrivacyViewController.swift` — please keep them in sync if you update one.
- `support.html` — FAQs + contact email.
- `terms.html` — full terms of use, including a section
  ("Subscriptions & Purchases (if applicable)") that explicitly notes
  SGPMAX currently has no paid features. Update this section when you add
  StoreKit IAP.
- `.nojekyll` — disables GitHub Pages' Jekyll processing.