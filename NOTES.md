# Notes

- **What broke:** `normalize_city` missed case-insensitive aliases (`"Bangalore"`), `min_years` grabbed the max number (`nums[-1]`) instead of the minimum (`0`), and `dedupe` failed on uppercase/whitespace duplicates.
- **What changed:** Updated `jobfeed/feed.py` to normalize case before alias lookup, take `min(nums)`, and deduplicate on normalized `(company, title, city)` without touching `tests/`.
- **Frontend built:** Built a single mobile-first `index.html` reading `data/jobs.json` with city filtering, keyword search, clear button, and newest-first sorting.
- **What was dropped:** Skipped pagination and a separate backend server to keep the frontend zero-build, lightweight, and easy to deploy statically within 90 minutes.
-