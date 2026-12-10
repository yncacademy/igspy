# igspy — Instagram accounts by niche

Companion site to Sifu Yik's Instagram Training (Sat 12 Dec 2026).

Pick a niche from the 377-niche map, open its full account list (Social
Blade Top 1,000 per list: Primary / Core / Any), filter by size band and
confidence, sort by followers or engagement, and search any handle from the
header. No login, no tracking, no server — static site only.

## Data

- Source: Social Blade Top 1,000 Instagram lists, English, followers sort,
  extracted overnight 9–10 Dec 2026 by DSH on Yik's Mac.
- 377 niches in 32 lanes, 1,131 lists, 919,921 rows, 448,671 unique accounts.
- Frozen snapshot for the training — not refreshed.
- **Data lives on Cloudflare R2, not in this repo** (the GitHub push path
  caps at 16 MB/file). Bucket: `yikreport-social-temp` (US jurisdiction),
  public domain `pub-7e0aee23f79743af9449b767d14cd26f.r2.dev`, prefix `igspy/`:
  `igspy/data/<slug>.json` (all rows, compact keys — see
  `build_data_full.py` for the key map) and `igspy/search-index.json`
  (powers the header handle search — unique usernames only).
  `index.html` fetches them via the single `DATA_BASE_URL` constant in
  `site_template.html`. CORS on the bucket allows GET/HEAD from
  `https://igspy.sifuyik.com` and `https://yncacademy.github.io`.
- Local copies of the data files are kept in `data/` + `search-index.json`
  in the workspace (`~/workspace/igspy/`) for rebuilds — they are NOT
  pushed to this repo. The upload zip for R2 is
  `igspy-data-for-r2.zip` (see UPLOAD_README.txt inside it).
- Angle lines are reused from ig.sifuyik.com (`yncacademy/Instagram-Niche`).
- Engagement values with a `*` (e.g. `1.34K`) are absolute figures shown by
  Social Blade for some small accounts, not rates — they are shown verbatim
  and excluded from engagement sorting.
- Check an account on Instagram before modelling it: classifications can be
  loose at Core / Any (the Tommie test).

## Rebuild

```
python3 build_data_full.py   # regenerates data/*.json + search-index.json
python3 build_site.py        # regenerates index.html from site_template.html
```

## Deploy

GitHub Pages, custom domain `igspy.sifuyik.com` (CNAME file). Push ONLY
`index.html`, `CNAME`, `README.md` to `main` — data goes to R2 (see above),
never to the repo. After the data is in R2: enable GitHub Pages on
`yncacademy/igspy` and add the DNS CNAME for `igspy.sifuyik.com`.
