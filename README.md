# Mint App Installer

![Mint App Installer](assets/mai.png)

**Mint App Installer** is a lightweight, 100% static web catalog for single-file console installers (`.mci`) designed for **Linux Mint**, **Ubuntu**, and **Debian-based** systems (`AMD64`).

Built with zero backend dependencies and a security-first mindset, it delivers fast, verifiable software installation instructions—including SHA256 checksums and GnuPG signatures—directly from a static edge deployment on **Vercel**.

---
### mint install page:
🔗 [mint app installer page](https://mai-ecru.vercel.app/)
---

## Key Features

- **Zero-Backend Static Architecture:** Pure HTML, CSS, and Vanilla JavaScript designed for instant global delivery via Vercel.
- **Dynamic JSON Catalog:** Tools are loaded from `catalog.json` with strict client-side schema validation (`id`, `url`, `name`, `tags`, `text`, `steps`).
- **Multi-Language Support:** Built-in localization powered by `locales.js` with persistent user preference via `localStorage`.
- **Interactive UI:** Hero carousel (Swiper), instant debounced search, accessible summary modals (`<dialog>`), and one-click code copying with a 3-second action lock.
- **Verifiable Installers:** Each catalog entry prioritizes integrity with SHA256 checksums, GnuPG signature verification, and official GitHub Release links.

---

## Featured Catalog Entry: Lazarus 4.8.0 & Free Pascal 3.2.2

The first featured package in the catalog (`/catalog/lazarus4800fp322/`) provides a complete, streamlined setup for **Lazarus 4.8.0** and **Free Pascal 3.2.2** on Debian-based Linux distributions:

- **Single `.mci` Installer:** Packages `lazarus-project 4.8.0-0`, `fpc-laz 3.2.2-210709`, and `fpc-src 3.2.2-210709` (~227 MB, packaged with `makeself`).
- **Capability Pack:** Optional helper script to install essential build and debug dependencies (`binutils`, `make`, `gdb`, `libgtk2.0-dev`).
- **Desktop Integration:** Optional script (`mci-filetype.sh`) to register the `.mci` file type and icon without requiring `sudo`.
- **Built-in Verification:** Clear terminal commands for checking both **SHA256** hashes and **GnuPG** detached signatures (`.asc`).

### Quick install page: 
🔗 [mai:quick install page](https://mai-ecru.vercel.app/catalog/lazarus4800fp322/)

### Lazarus mint installer repository: 
🔗 [https://github.com/codebabel-appbag/Lazarus/blob/main/installers/README.md](https://github.com/codebabel-appbag/Lazarus/blob/main/installers/README.md)

### Lazarus mint installer release files:
🔗 [https://github.com/codebabel-appbag/Lazarus/releases/tag/installer%2Flinuxmint_similar](https://github.com/codebabel-appbag/Lazarus/releases/tag/installer%2Flinuxmint_similar)

## Security & Hardening

Security is enforced at both the HTTP delivery layer (`vercel.json`) and the client runtime layer (`app.js` / `script.js`):

- **Strict Content Security Policy (CSP):** `default-src 'none'`, `script-src 'self'`, `base-uri 'none'`, `form-action 'none'`, and `frame-ancestors 'none'`.
- **HTTP Security Headers:** Global enforcement of `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy: same-origin`.
- **Explicit JSON Content-Type:** Ensures `*.json` assets are served strictly as `application/json; charset=utf-8`.
- **XSS & DOM Safety:** All dynamic text is inserted exclusively via `textContent` (no `innerHTML` or `eval`). External links use `target="_blank" rel="noopener noreferrer"`.
- **Path Traversal & Schema Validation:** `catalog.json` entries are filtered against strict regex patterns (`^[a-z0-9_-]+$` for IDs and `^catalog/[a-z0-9_-]+/$` for URLs) before rendering.
- **Race Condition Mitigation:** Critical action buttons (`Copy`, search submit, modal triggers, cookie consent) implement a 3-second lock using `WeakMap`/timer cleanup to prevent duplicate execution.

---

## Project Structure

```text
.
├── assets/                     # Logos, banners, and Open Graph images
├── catalog/
│   └── lazarus4800fp322/       # Lazarus 4.8.0 & Free Pascal installer page
│       ├── assets/
│       ├── index.html
│       ├── script.js
│       └── style.css
├── vendor/                     # Local Swiper CSS/JS assets
├── 404.html                    # Custom static 404 page with auto-redirect
├── app.css                     # Main stylesheet
├── app.js                      # Core catalog logic, search, i18n, and guards
├── catalog.json                # Public catalog registry
├── index.html                  # Main landing page
├── locales.js                  # Translation dictionaries
├── robots.txt                  # Search engine crawler rules
├── sitemap.xml                 # XML sitemap
└── vercel.json                 # Routing (trailingSlash) & HTTP security headers
```

---

## Deployment on Vercel

1. **Connect Repository:** Import this repository into Vercel as a static project (no build command or backend framework required).
2. **Update Domain Placeholders:** After your first deployment, replace `https://SEU-PROJETO.vercel.app` with your live Vercel URL in:
   - `index.html`
   - `catalog/lazarus4800fp322/index.html`
   - `robots.txt`
   - `sitemap.xml`
3. **Verify Headers:** Open your browser DevTools (**Network** tab) and confirm that `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Cross-Origin-Opener-Policy: same-origin` are present on responses.

---

## License & Author

Packaged and maintained by **codebabel** — [GitHub](https://github.com/codebabel-appbag).
