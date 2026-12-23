# beacon

Two protected preview pages. Both are password gated and encrypted at rest.

| File | Page |
|---|---|
| `index.html` | Comparison landing page |
| `ads.html` | Ads, posts and banners preview |

Contents are AES-256-CBC encrypted with a PBKDF2-SHA256 key (250,000 iterations)
and verified with HMAC-SHA256. Nothing renders until the password is entered.
Both pages carry `noindex, nofollow, noarchive, nosnippet`.
