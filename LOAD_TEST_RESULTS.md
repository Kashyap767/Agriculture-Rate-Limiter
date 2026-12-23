# Load Test & Benchmark Results (Before vs. After)
- **BEFORE (Unprotected Baseline):** 35/35 requests allowed (200 OK), 0 blocked (429). Brute-force login: 15/15 attempts hit auth logic.
- **AFTER — Public API Burst (/api/v1/mandi-prices, 35 reqs):** Time = 0.855s | Throughput = 40.9 req/s | Statuses = {200: 23, 429: 12} (20 allowed, 15 rate-limited)
- **AFTER — Login Brute-Force Burst (/api/v1/login, 15 reqs):** Time = 0.356s | Throughput = 42.2 req/s | Statuses = {401: 5, 429: 10} (5 auth attempts, 10 blocked with 429)
- **Admin Rule Change Audit:** {'message': 'Limit updated and audited', 'previous': 5, 'current': 3.0}

## Sample Audit Trail Records
| Timestamp (UTC) | Actor | Action | Target Key | Previous Value | New Value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-23T07:36:38.313427+00:00 | admin:fpo_admin_01 | CONFIG_UPDATED | login_capacity | 5 | 3.0 |
| 2026-12-23T07:36:38.300277+00:00 | user:anonymous|ip:127.0.0.1 | TOKEN_CONSUMED | rl:route:/admin/update-limit:id:127.0.0.1 | 20.00 | 19.00 |
| 2026-12-23T07:36:38.289341+00:00 | user:anonymous|ip:127.0.0.1 | TOKEN_CONSUMED | rl:ip:127.0.0.1 | 11.42 | 10.78 |
| 2026-12-23T07:36:38.263552+00:00 | user:anonymous|ip:127.0.0.1 | RATE_LIMITED | rl:login:127.0.0.1 | 0.02 | 0.03 |
| 2026-12-23T07:36:38.252337+00:00 | user:anonymous|ip:127.0.0.1 | TOKEN_CONSUMED | rl:ip:127.0.0.1 | 12.18 | 11.42 |
