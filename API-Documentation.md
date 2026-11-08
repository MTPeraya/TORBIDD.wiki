# TORBIDD — REST API Documentation

## 1. Base URL & Common Conventions

- **Base URL**: `/api`
- **Request & Response Format**: `application/json`
- **Authentication**: Session cookie / Bearer token (where required)
- **Validation**: Strict server-side validation via **Zod** schemas.

---

## 2. API Endpoints

### 2.1 Opportunities & Projects

#### `GET /api/projects`
Retrieves a paginated, filterable list of active procurement opportunities.

**Query Parameters:**
- `search` (string): Keyword matching project name, summary, or department.
- `department` (string): Filter by government agency / BMA department.
- `category` (string): `Website` | `Mobile App` | `AI` | `Database`
- `budget` (string): `under5m` | `5to10` | `10to20` | `above20m`
- `deadline` (string): `within7` | `within30` | `moreThan30`
- `hideClosed` (boolean): `true` to exclude closed or awarded tenders.

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "670a1b2c3d4e5f6a7b8c9d0e",
      "externalProjectId": "BMA-68-0012",
      "projectName": "โครงการพัฒนาระบบศูนย์กลางบริการประชาชนอัจฉริยะ (BMA Smart Portal)",
      "agencyName": "สำนักยุทธศาสตร์และประเมินผล",
      "category": "Website",
      "budget": 18500000,
      "publishDate": "2026-10-01T00:00:00.000Z",
      "deadline": "2026-11-20T16:30:00.000Z",
      "status": "open",
      "is_software": true,
      "ai_confidence": "High"
    }
  ],
  "total": 48,
  "page": 1,
  "pageSize": 20
}
```

#### `GET /api/projects/[id]`
Retrieves full details for a single procurement project, including extracted TOR qualification criteria and procurement timeline.

---

### 2.2 Historical Price Analytics

#### `GET /api/historical`
Provides historical awarded contract data and statistical benchmarks.

**Query Parameters:**
- `category` (string): Filter by software category.
- `department` (string): Filter by agency.
- `year` (number): Filter by fiscal year (e.g., `2024`, `2025`).
- `stats` (boolean): If `true`, includes 5-number statistical summary (Min, Q1, Median, Q3, Max, StdDev).
- `agencies` (boolean): If `true`, returns spending breakdown aggregated by department.

**Response `200 OK`:**
```json
{
  "data": [...],
  "total": 16,
  "stats": {
    "Website": {
      "min": 4200000,
      "q1": 7800000,
      "median": 12500000,
      "q3": 18900000,
      "max": 34000000,
      "mean": 13450000,
      "stdDev": 4210000
    }
  },
  "agencies": [
    {
      "departmentKey": "สำนักยุทธศาสตร์และประเมินผล",
      "totalBudget": 92400000,
      "projectCount": 6,
      "avgBudget": 15400000,
      "primaryCategory": "Website"
    }
  ]
}
```

---

### 2.3 User Bookmarks

#### `GET /api/bookmarks`
Returns array of saved project IDs for the current user/session.

#### `POST /api/bookmarks`
**Request Body:**
```json
{
  "projectId": "670a1b2c3d4e5f6a7b8c9d0e"
}
```

#### `DELETE /api/bookmarks/[id]`
Removes the specified project from saved bookmarks.

---

### 2.4 User Alert Preferences

#### `GET /api/settings`
Returns current user alert thresholds, notifications toggles, and interested categories.

#### `PUT /api/settings`
**Request Body:**
```json
{
  "emailNotif": true,
  "dailyDigest": true,
  "closingAlert": true,
  "newProjectAlert": true,
  "interestTags": ["Website", "AI", "Cloud"],
  "budgetMin": 5000000,
  "budgetMax": 30000000,
  "language": "th"
}
```

---

### 2.5 Vertex AI Service Routes (Server-Side)

#### `POST /api/ai/classify`
Classifies a raw procurement title and description.
- **Request**: `{ "title": "...", "description": "..." }`
- **Response**: `{ "category": "AI", "confidence": "High", "reasoning": "..." }`

#### `POST /api/ai/extract`
Parses a TOR PDF document to extract bidder qualification rules.
- **Request**: `{ "documentUrl": "https://..." }`
- **Response**: Structured qualification criteria array with mandatory flags.

---

### 2.6 Admin & Ingestion Operations

#### `POST /api/ingestion/sync`
Triggers an immediate ingestion pass across BMA e-Procurement and e-GP portals.

#### `GET /api/admin/sync-logs`
Retrieves audit logs of past crawler sync runs with error counts and run durations.