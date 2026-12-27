# Vestigo website starter

A minimal, responsive GitHub Pages website for https://vestigoapp.eu.

## Files
- `index.html` – homepage
- `style.css` – responsive styling
- `privacy/index.html` – privacy page placeholder
- `assets/vestigo-wordmark.png` – supplied original wordmark
- `assets/vestigo-app-icon.webp` – supplied original app icon

## Before publishing
1. Replace the placeholder content in `privacy/index.html` with the approved privacy policy.
2. Confirm the Google Play URL in `index.html` (currently uses package `eu.vestigoapp.vestigo`).
3. The Google Play badge is the official English badge image hosted by Android Developers:
   `https://developer.android.com/images/brand/en_generic_rgb_wo_60.png`
4. Publish the repository using GitHub Pages.

The site does not modify or require any Zoho Mail DNS records. DNS configuration for the apex domain and `www` should be done separately while preserving existing MX, SPF and DKIM records.
