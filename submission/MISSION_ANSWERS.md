# Day 12 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found
1. Hardcode secrets trong code (API key, DB URL).
2. Không có config management: DEBUG/MAX_TOKENS hardcoded.
3. Dùng print thay vì logging chuẩn và log ra secret.
4. Không có health check / readiness endpoint.
5. Port/host cố định (localhost:8000) + reload bật cứng trong production.

### Exercise 1.3: Comparison table
| Feature | Develop | Production | Why Important? |
|---------|---------|------------|----------------|
| Config | Hardcode trong code | Đọc từ env (config.py/settings) | Dễ đổi giữa môi trường, tránh sửa code/commit secrets |
| Secrets | Hardcode + có thể log ra | Không hardcode, không log secret | Bảo mật, tránh lộ key |
| Port/Host | Cố định `localhost:8000` | `0.0.0.0` + `PORT` env | Chạy được trong container/cloud |
| Health check | Không có | `GET /health` | Platform monitor & auto‑restart |
| Readiness | Không có | `GET /ready` với readiness flag | Load balancer chỉ route khi sẵn sàng |
| Logging | `print()` | Structured JSON logging | Dễ parse/monitor/trace |
| Shutdown | Tắt đột ngột | Handle SIGTERM + graceful | Không mất request đang xử lý |

## Part 2: Docker

### Exercise 2.1: Dockerfile questions
1. Base image: python: 3.11
2. Working directory: /app
...

### Exercise 2.3: Image size comparison
- Develop: 424 GB
- Production: 56.5 MB
- Difference: 86.6%


## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment
- URL: https://resourceful-insight-production-c0c9.up.railway.app/

![alt text](image.png)

## Part 4: API Security

### Exercise 4.1-4.3: Test results
{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}
{"detail":"Invalid API key."}

4.2
```bash Lấy token
$ curl http://localhost:8000/auth/token -X POST \
  -H "Content-Type: application/json" \
  -d '{"username": "student", "password": "demo123"}'
{"access_token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJzdHVkZW50Iiwicm9sZSI6InVzZXIiLCJpYXQiOjE3NzY0MjA2MjEsImV4cCI6MTc3NjQyNDIyMX0.CPSWbRWpM0-mOScgNcDudrBa21heNJS8qCN0JaLD1cg","token_type":"bearer","expires_in_minutes":60,"hint":"Include in header: Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."}
```

```bash Dùng token để gọi API
$ TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJzdHVkZW50Iiwicm9sZSI6InVzZXIiLCJpYXQiOjE3NzY0MjA2MjEsImV4cCI6MTc3NjQyNDIyMX0.CPSWbRWpM0-mOScgNcDudrBa21heNJS8qCN0JaLD1cg"
curl http://localhost:8000/ask -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "Explain JWT"}'
{"question":"Explain JWT","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":9,"budget_remaining_usd":1.9e-05}}
```




### Exercise 4.4: Cost guard implementation
**Thiết kế:**
- 2 mức budget: per-user mỗi ngày (`$1`) và global mỗi ngày (`$10`)
- Tính cost theo GPT‑4o‑mini: `$0.15/1M input`, `$0.60/1M output`
- `check_budget()` gọi **trước** khi request; `record_usage()` gọi **sau** khi có token thực
- Vượt per-user → **402** (kèm used/budget/resets_at), vượt global → **503**
- Reset mỗi ngày trong `_get_record()` khi `day` khác hôm nay
**Test nhanh:** gọi `/me/usage` sau vài request thấy `requests`, `input_tokens`, `output_tokens`, `cost_usd` tăng đúng; budget còn dư vì mock trả lời ngắn.
**Ghi chú:** dữ liệu hiện lưu in‑memory (singleton dict), nên khi scale nhiều instance sẽ lệch; Part 5 chuyển state ra Redis.

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes
1. **Health/Ready:** `/health` trả status + uptime; `/ready` dựa `_is_ready` và dependencies. Fail health → restart container, fail ready → ngừng route traffic.
2. **Graceful shutdown:** bắt SIGTERM/SIGINT, `timeout_graceful_shutdown=30`; middleware đếm in‑flight, lifespan chờ hoàn tất trước khi tắt.
3. **Stateless với Redis:** state (session/rate/budget) lưu Redis để mọi instance dùng chung; fallback in‑memory chỉ phù hợp dev.
4. **Load balancing:** Docker Compose chạy redis + 3 agent + nginx; Nginx round‑robin qua 3 instance (đã fix Dockerfile/requirements/compose path/.env.local).
5. **Test stateless:** session qua nhiều instance vẫn giữ lịch sử; test script cho thấy các request được chia đều và history không mất.

## Part 6: Final Project — Production Agent

Implementation is in `06-lab-complete/`. All CODE_LAB steps map to existing files: config in `app/config.py`, full app in `app/main.py`, auth/rate/cost inline, Dockerfile + compose ready. Local check passed **20/20**.

**Bugs fixed:** missing `utils/` package, invalid `response.headers.pop`, wrong `useradd` home dir, and hardcoded port in `CMD` (now `${PORT:-8000}` via `sh -c`).

`check_production_ready.py`: 20/20 checks passed (files, security, endpoints, Docker).


### Deployment

- **Service name on Railway:** `superb-patience-production-9495` (initialized random)
- **Public URL:** https://superb-patience-production-9495.up.railway.app
- **Root directory on Railway:** `06-lab-complete`
- **Builder:** DOCKERFILE (Railway picks up `railway.toml`)

### End-to-end tests on live URL

**/health (public):**
```json
{"status":"ok","version":"1.0.0","environment":"development","uptime_seconds":747.4,"total_requests":6,"checks":{"llm":"mock"},"timestamp":"2026-04-17T14:53:42.685585+00:00"}

**Rate limit:** chạy `--workers 2` → mỗi worker có `_rate_windows` riêng, nên limit thực tế = `RATE_LIMIT_PER_MINUTE × workers` (20 thay vì 10). Đây là vấn đề scale; giải pháp chuẩn là rate limit bằng Redis (đã có ở Part 5). Lab giữ in‑memory và ghi chú. Spam 30 requests thấy lẫn 200/429 khi window đầy.

### Tự đánh giá theo rubric

| Tiêu chí | Điểm | Minh chứng |
|----------|------|------------|
| Chức năng | 20 | `/ask` trả lời từ mock LLM; endpoints hoạt động đúng |
| Docker | 15 | Multi-stage, ~186 MB, non-root, HEALTHCHECK, `sh -c` CMD dùng `$PORT` |
| Bảo mật | 20 | API key (401/403), rate limit 429 + Retry-After, cost guard 402, security headers |
| Độ tin cậy | 20 | `/health` vs `/ready`, SIGTERM + lifespan shutdown, `_is_ready` |
| Khả năng scale | 15 | Redis stateless ở Part 5; Part 6 còn in‑memory (đã nêu caveat) |
| Deploy | 10 | URL public, auto-deploy, healthcheck pass, env vars qua dashboard |



