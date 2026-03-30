# JSON API

All historical data collected by this project is stored in the [`meta`](https://github.com/Bittu5134/GH-Follow-Tracker/tree/meta) branch of this repository. Since the data is stored as flat JSON files, you can use them as a free, persistent API to power your own applications, scripts, or custom dashboards.

---

## Endpoints

### 1. Individual User History
This endpoint provides the full time-series data for a specific user, including every recorded follower change.

**URL Format:** `https://raw.githubusercontent.com/Bittu5134/GH-Follow-Tracker/refs/heads/meta/data/user/<USERNAME>.json`

**Example Payload:**
```json
{
    "username": "bittu5134",
    "id": 89441005,
    "createdAt": "2021-08-24T05:16:09Z",
    "firstTracked": "2026-03-27T11:49:40Z",
    "history": [
        { "timestamp": "2022-01-25T14:30:00Z", "followerCount": 1 },
        { "timestamp": "2025-04-01T09:00:00Z", "followerCount": 2 },
        // ... historical data points
        { "timestamp": "2026-03-28T12:00:00Z", "followerCount": 55 }
    ]
}
```

### 2. Global Tracking List
This endpoint returns a summary of all users currently being tracked by the system (users who have starred the repository).

**URL Format:** `https://raw.githubusercontent.com/Bittu5134/GH-Follow-Tracker/refs/heads/meta/data/stars.json`

**Example Payload:**
```json
{
  "bittu5134": {
    "id": 89441005,
    "createdAt": "2021-08-24T05:16:09Z",
    "followers": 55,
    "firstTracked": "2026-03-27T13:46:57Z"
  },
  "octocat": {
    "id": 583231,
    "createdAt": "2011-01-25T18:44:36Z",
    "followers": 1240,
    "firstTracked": "2026-03-28T10:00:00Z"
  }
}
```

---

## Data Freshness & Limits

* **Update Frequency:** The tracking engine runs **every hour**. Data is fetched from the GitHub API and committed to the `meta` branch automatically.
* **Opt-in Latency:** After a user stars the repository, it can take **up to one hour** for their profile to appear in the global list and for historical tracking to begin.
* **GitHub CDN:** Since these files are served via `raw.githubusercontent.com`, they are subject to GitHub's caching. If you need the absolute latest data, you may need to append a cache-busting query parameter (e.g., `?t=12345`) to the URL in some environments.
