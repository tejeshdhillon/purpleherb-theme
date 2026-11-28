# purpleherb Shopify theme

Online Store 2.0 theme for **purpleherb.in** (superfood brand: Kashmiri Saffron, Himalayan/Kashmiri Honey, Sea Buckthorn Pure Pulp, Sea Buckthorn Quad Omega Powder, Himalayan Shilajit). Ultra-premium, minimal, purple.
Theme files sit at the repo root and sync with Shopify through GitHub (a push updates the connected theme).

## Branches (important)
- `main` = the theme with **no checkout app code**. Make all design changes here.
- `razorpay-magic-checkout` = `main` + Razorpay Magic Checkout (`snippets/razorpay-magic-checkout.liquid` and one `{% render 'razorpay-magic-checkout' %}` line before `</body>` in `layout/theme.liquid`). This is the branch that goes live.
- After design changes on `main`: `git checkout razorpay-magic-checkout && git merge main && git push`. Never remove the Razorpay snippet or its render line.
- Ask which branch to work on if the user does not say.

## Store and checkout
- Primary domain: www.purpleherb.in. Store admin handle: purpleherbstore.
- The basket is the store's own **Shopify cart** (`/cart/update.js`, `/cart.js`). "Checkout securely" and "Buy it now" press Shopify's standard checkout button (`name="checkout"`, hidden `#ph-checkout-btn` in `layout/theme.liquid`), which Razorpay Magic Checkout hooks into. Keep that standard button; do not build a custom checkout.
- Product handles: `kesar`, `superfood-2` (honey), `sea-buckthorn-juice` (pulp), `himalayan-shilajit`, `sea-buckthorn-quad-omega-powder`.
- Live prices and variants come from `snippets/ph-live-data.liquid` (`PH.liveRaw`); `assets/catalog.js` holds product copy, images and variant ids.
- Header account icon shows only when Theme settings > Checkout & login > "Account / login page URL" is set.

## Code layout
- `assets/site.js` shared layout, menu, cart, toasts, logo motion; `assets/product.js`; `assets/catalog.js`; `assets/style.css`.
- `sections/ph-*.liquid` are the page sections; `templates/*.json` just point at them. Section schemas must not use `"tag": "main"` (invalid).
- Assets are flat (no subfolders).

## Do not edit by hand
- `config/settings_data.json` and `config/markets.json` are written by Shopify's theme editor.

## Design rules
- Palette: NIGHT #231A4A, DEEP #362A5C, PLUM #45346B, LAV #EEE8F8, MIST #F7F4FC, LABEL #5F4BB6, ITAL #8B78D4, plus product tints (saffron #A0213A, honey #8C5508, sea buckthorn #A8480A, shilajit #1D1928).
- Fonts: Inter Tight / Inter, with the Leulasy script for the logo-style headline. Home hero is a purple-to-white gradient.
- Tone: simple, trustworthy, not over-technical. No disease or medical claims, no over-claims; keep language flexible.

## Testing without a live store
Render with a mock Shopify page and Playwright (Chrome at /usr/bin/google-chrome); check `node --check assets/site.js` and that JSON files parse.
