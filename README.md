# used-car-value-germany

## Cleaning log

Starting data: 251,079 listings (AutoScout24 Germany, 2023, via Kaggle).

| # | Rule | Rows removed | Why |
|---|------|-------------|-----|
| 1 | Dropped rows where price, year or power weren't numbers | 327 (0.13%) | Seller text with commas shifted columns, so the values in those rows are unreliable |