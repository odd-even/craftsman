# Drop folder — full-size screenshots

Put original screenshots here. Chat compresses images. Files in this folder stay full resolution.

1. Copy screenshots into `drop/`.
2. Say **process drop**.
3. They get renamed `YYYY-MM-DD_short-description.ext`, moved into `_assets/YYYY-MM/<source>/` (the report month), and logged.

| If the screenshot is… | It goes to |
|------------------------|------------|
| Google Business Profile | `_assets/YYYY-MM/gbp/` |
| Google reviews | `_assets/YYYY-MM/reviews/` |
| Google Search Console | `_assets/YYYY-MM/gsc/` |
| Google Analytics | `_assets/YYYY-MM/ga4/` |
| Vercel Analytics or Speed Insights | `_assets/YYYY-MM/vercel/` |
| Prior-site Squarespace (legacy only) | `_assets/YYYY-MM/squarespace/` |
| Vendor dashboards | `_assets/YYYY-MM/vendors/` |
| Anything else | `_assets/YYYY-MM/misc/` |

The live site is not on Squarespace. Prior-site Squarespace shots are legacy context only. Prefer quality WebP when filing (`cwebp -q 90`).
