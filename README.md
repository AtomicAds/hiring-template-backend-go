# Backend Engineer (Go) Assignment

## Problem Statement

Build a **Campaign Data Ingestion Service** that fetches data from external APIs, processes it, stores it, and exposes it via a REST API.

AtomicAds ingests campaign performance data from multiple advertising platforms. This data needs to be fetched periodically, normalized, and made queryable for dashboards.

---

## Requirements

### Core Features

1. **Data Ingestion**
   - Fetch data from a public API (see Data Sources)
   - Parse, validate, and normalize the data
   - Store in a database
   - Handle API failures gracefully

2. **REST API**
   ```
   GET  /api/v1/campaigns          - List with pagination, sorting, filtering
   GET  /api/v1/campaigns/:id      - Single campaign
   GET  /api/v1/campaigns/stats    - Aggregated statistics
   POST /api/v1/campaigns/refresh  - Trigger manual data refresh
   ```

3. **Background Processing**
   - Periodic data refresh (configurable interval)
   - Must not block API requests
   - Graceful handling of refresh failures

4. **Error Handling**
   - Meaningful error responses
   - Proper HTTP status codes
   - Logging

### API Response Format

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

### Non-Functional Requirements

- API response time < 100ms (p95)
- Handle 100 concurrent requests
- Graceful shutdown (drain connections)

---

## Tech Stack

| Requirement | Specification |
|-------------|---------------|
| Language | Go 1.21+ |
| API Framework | Your choice (Gin, Echo, Chi, net/http) |
| Database | Your choice (PostgreSQL, SQLite, in-memory) |

---

## Data Sources

Use ONE of these public APIs:

### Option 1: DummyJSON Products
```
GET https://dummyjson.com/products?limit=100
```
- Docs: https://dummyjson.com/docs/products

### Option 2: CoinGecko (Crypto Markets)
```
GET https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&per_page=100
```
- Docs: https://www.coingecko.com/en/api/documentation

### Option 3: Open-Meteo (Weather)
```
GET https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m
```
- Docs: https://open-meteo.com/en/docs

Treat the fetched data as "campaign data" — map fields appropriately.

---

## Evaluation Criteria

| Criteria | Weight | What We Look For |
|----------|--------|------------------|
| Code Organization | 25% | Project structure, package design, Go idioms |
| API Design | 20% | RESTful principles, consistent responses, proper status codes |
| Concurrency | 20% | Goroutines, channels, sync primitives, no races |
| Error Handling | 15% | No ignored errors, meaningful messages, resilience |
| Database Design | 10% | Schema design, query efficiency, migrations |
| Documentation | 10% | README, code comments where needed |

---

## Submission Checklist

- [ ] Working application that builds and runs
- [ ] All endpoints functional
- [ ] README with:
  - [ ] Setup and run instructions
  - [ ] API documentation
  - [ ] Design decisions
  - [ ] Tradeoffs
- [ ] No race conditions (`go test -race`)
- [ ] (Bonus) Dockerfile
- [ ] (Bonus) Tests

---

## What We're Looking For

**Go Idioms**
- Proper error handling (`if err != nil`)
- Interface usage
- Package structure

**Concurrency**
- Background jobs don't block requests
- Proper context cancellation
- No data races

**API Design**
- Consistent response format
- Proper HTTP methods and status codes
- Input validation

**Resilience**
- What happens when external API is slow/down?
- Graceful degradation

---

## What to Avoid

- Ignoring errors or using `_`
- `panic` in request handlers
- Race conditions
- Hardcoded configuration
- No tests or documentation

---

## Bonus Points

- Docker Compose with database
- Rate limiting middleware
- Request logging middleware
- Health check endpoint (`/health`)
- Prometheus metrics (`/metrics`)
- Database migrations
- Integration tests
- Graceful shutdown with timeout

---

## Time Expectation

This assignment is designed to take **3-4 hours**.

Focus on correctness and idiomatic Go over feature completeness.

---

Good luck! We're excited to see your approach.
