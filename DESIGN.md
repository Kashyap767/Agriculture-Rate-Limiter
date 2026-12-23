# System Design: Distributed Rate Limiter for FPO Public APIs

## 1. Architecture Diagram
\\\	ext
[Farmer App / Web] ---> [Load Balancer] ---> [FastAPI Nodes (RL Middleware)]
                                                    |             |
                                                    v             v
                                            [Redis Cluster]  [Audit DB]
                                            (Lua TokenBkt)   (SQLite/PG)
\\\

## 2. Trade-Offs Considered
- **Token Bucket vs Fixed Window:** Chosen Token Bucket because rural farmers face intermittent internet and send bursts when reconnecting; allows controlled bursts without boundary spikes.
- **Redis Lua Script:** Atomic execution prevents race conditions across multiple API instances.
- **Layered Keys (IP + User + Route):** Protects \/login\ strictly (5/min) while allowing higher burst capacity (20 req) on public mandi price routes.
- **Audit Trail:** Every token consumption and admin limit update records \ctor\, \	imestamp\, \previous_value\, and \
ew_value\.

## 3. Load Test Results (Before vs After)
- **Before (No Limiter):** 35/35 requests passed on \/mandi-prices\; 15/15 brute-force login requests hit auth logic.
- **After (Token Bucket):** 20 requests passed (200 OK) and 15 blocked (429) on \/mandi-prices\; 5 login attempts processed (401) and 10 blocked (429).
