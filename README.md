# KOTOKA - SHIZUKU LP

Production landing page for `古都華のしずく`.

## Current Scope

- Production LP at `/`, based on the selected Plan B design.
- Recipe page at `/recipe/`.
- `/mobile-b/` redirects to `/` for backward-compatible preview links.
- Former A/C/English pages have been removed from public navigation.
- Shopify or another external EC link can be added later.

## Local Preview

```bash
python3 -m http.server 8090
```

Open `http://localhost:8090/`.

## Key Files

- `index.html`: Production Plan B LP.
- `recipe/index.html`: Recipe page.
- `assets/lp2026/css/site.css`, `assets/lp2026/css/flow.css`: Production LP and recipe page styling.
- `assets/lp2026/img/`: Production images.
- `REMOVED_PAGE_COPY_NOTES.md`: Reusable product facts and copy notes extracted from removed A/C pages.

## Replacement Notes

- Replace `mailto:info@example.com` purchase/contact links when Shopify or another EC destination is finalized.
- Strengthen the bag-included gift appeal once real bag, box, and bottle photography is available.
