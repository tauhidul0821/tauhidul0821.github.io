# Interview Plan: Senior Software Engineer (Frontend)

Interview: 7 January. Start: 27 December.

**Goal:** show that you lead frontend, and that you can read, debug and safely change backend code. You do not need to sound like a backend expert.

## How to use this file every day

1. Read the section for today (see the schedule).
2. Close the file and explain it **out loud in English**, as if to an interviewer.
3. Do the exercise before you open the answer.
4. Write down what you could not explain. Start with it tomorrow.

## Schedule

| Date | Focus | Done when you can |
|---|---|---|
| 27 Dec | Section 1: the two architectures | Draw both request flows from memory |
| 28 Dec | Section 2: one request, step by step | Say what each layer does in one sentence |
| 29 Dec | Section 3: login and JWT | Explain 401 vs 403, and access vs refresh token |
| 30 Dec | Section 4: scheduled jobs (reading) | Explain idempotency with a real example |
| 31 Dec | Section 7: hotel terms | Calculate ADR, RevPAR and ROAS |
| 1 Jan | Section 9: write your stories | Have 5 stories in note form |
| 2 Jan | Section 5: SQL, all 7 exercises | Do exercises 1, 2 and 3 without help |
| 3 Jan | Section 6: Python exercise, repeat SQL | Fix the script without the answer |
| 4 Jan | Section 4 again, Section 8: build the endpoint | Write a GET and a POST yourself |
| 5 Jan | Section 10: Angular and leadership | Answer each question in 2 minutes |
| 6 Jan | Section 11: mock interview, then rest | Answer all 12 questions out loud |

27 December to 1 January are travel days, so they are mostly reading: 30 to 45 minutes each. **If you lose days, do sections 2, 4 and 5 first.**

## 1. The two architectures

| | Old: `cogwheel_analytics` | New: `CogwheelAnalytics` |
|---|---|---|
| Flow | Route → CRUD → DB | Route → Controller → Service → Repository → DB |
| Main content | GA4, Google Ads, Meta and review jobs, dashboards, reports | Users, roles, permissions, hotels, enterprises, brands |
| Login and permission | `Depends(get_current_user(...))` in the route | `RequestHandler` runs it before the controller |
| Job queue | Celery + Redis | Celery + RabbitMQ |
| Job timezone | Asia/Dhaka | UTC |
| Study it for | Jobs, pandas, SQL | Clean structure, auth, tests |

The new system also copies its main data back to the old database, so the old one keeps working during the move.

**Say this:** "The old system is simple, but routes, queries and business rules are close together. The new one separates them, so each part is easier to test and change. The cost is more files for a small feature."

### Node words you already know

| Node | Python here |
|---|---|
| Express router | FastAPI `APIRouter` |
| Joi, Zod | Pydantic |
| Sequelize, Prisma | SQLAlchemy, SQLModel |
| Bull, node-cron | Celery worker, Celery beat |
| Prisma migrate | Alembic |
| `package.json` | `pyproject.toml` (new), `requirements.txt` (old) |
| `async` / `await` | `async` / `await`, the same idea |
| Constructor injection (Angular) | `@inject` in `__init__` (new), `Depends` (old) |

## 2. One request, step by step (new architecture)

Example: `POST /location-types/create` with `{"name": "Airport"}`

```text
Browser
  → Route            URL match, Pydantic checks the body
  → RequestHandler   open DB session, find the user, check permission
  → Controller       says which permission is needed, calls the service
  → Service          business rules: is the name already used?
  → Repository       SQL only
  → PostgreSQL
  ← RequestHandler   success: COMMIT, error: ROLLBACK, then wrap the response
```

Read these files in this order:

1. [routes.py](src/location_type/routes.py)
2. [request_handler.py](src/core/request_handler.py#L572), the function `handle_request`
3. [controllers.py](src/location_type/controllers.py)
4. [services.py](src/location_type/services.py)
5. [repositories.py](src/location_type/repositories.py)
6. [test_location_type_api.py](tests/location_type/test_location_type_api.py), which shows how it is tested

Then read the old version of the same feature: [route](../cogwheel_analytics/apps/api/v2/location_type.py) and [CRUD](../cogwheel_analytics/apps/crud/location_type.py).

### Ideas to understand

- **`flush` vs `commit`:** `flush` sends the SQL, but it can still be undone. `commit` makes it permanent. The repository only flushes. `RequestHandler` commits once at the end, so a request saves everything or nothing.
- **Soft delete:** delete sets `deleted_at` and keeps the row. Every read must then filter `deleted_at IS NULL`.
- **Two checks for a duplicate name:** the service checks first, to give a clear message. The database also has a unique index, because two requests can arrive at the same moment.
- **PATCH:** a field you do not send stays the same. A field sent as `null` is cleared, if the column allows it.

### Check yourself

1. Which layer catches a duplicate name, and why not the route?
2. Who commits, and why is that safer?
3. Why keep a unique index if the service already checks?

<details><summary>Answers</summary>

1. The service. It is a business rule and needs a database check. The route only checks the shape of the data.
2. `RequestHandler`, once, at the end. If a later step fails, everything before it is rolled back too.
3. Two requests can both pass the check before either one saves. Only the database can stop that.

</details>

## 3. Login, JWT and permissions

**The flow:**

1. The user logs in with email and password. The API returns an **access token** and a **refresh token**.
2. Angular sends `Authorization: Bearer <access token>` on each request, using an interceptor.
3. When the access token expires, the API answers 401. The frontend calls `/auth/refresh` and tries the request again.

**In our new backend:**

- Each user has their own signing key, stored encrypted. Changing that key makes that user's old tokens invalid.
- The API reads the email from the token only to find the user. It then **verifies the signature** before it trusts the token.
- A refresh token is not accepted for normal requests.
- Permissions come from the enterprise's features, then the user's role, then settings for that one user. Superusers skip these checks.

Read: [backends.py](src/auth/backends.py) and [permissions.py](src/auth/permissions.py).

| Code | Meaning | Frontend action |
|---|---|---|
| 400 | Bad data | Show field errors (plain FastAPI uses 422) |
| 401 | We do not know who you are | Refresh the token, or go to login |
| 403 | We know you, but you are not allowed | Show "no access", do not log out |
| 404 | Not found, or hidden from you | Show "not found" |
| 500 | Server bug | Show a general error, check Sentry |
| 504 | The server took too long | Move the work to a background job |

**Token storage tradeoff:** `localStorage` is simple, but an XSS attack can read it. An `HttpOnly` cookie cannot be read by JavaScript, but then you need CSRF protection.

**Important sentence:** "Hiding a button in Angular is user experience, not security. The API must check permission too."

## 4. Scheduled jobs

```text
Beat (the clock) → Queue (Redis or RabbitMQ) → Worker (runs the Python function) → DB
```

### Read a cron time

| `crontab(...)` | Meaning |
|---|---|
| `minute=0, hour=2` | Every day at 02:00 |
| `minute=59, hour=0` | Every day at 00:59 |
| `minute=0, hour=3, day_of_week=0` | Every Sunday at 03:00 |

Always ask **which timezone**. Midnight in Dhaka is 18:00 UTC on the day before.

### Example A: a job that is safe to run twice

[data_ingestion_row_insert](../cogwheel_analytics/apps/celery_tasks/miscellaneous_task.py#L194), every night at 00:59:

1. Find active hotels with no row for this month.
2. Build one row for each.
3. Insert 1,000 at a time, commit each batch.

If it crashes halfway, the next run only finds the hotels that are still missing. This is **idempotency**: running it again gives the same result, with no duplicates.

### Example B: getting data from GA4

[google_analytics_update](../cogwheel_analytics/apps/celery_tasks/google_analytics.py#L44), once a day. For each hotel it calls GA4, then deletes the old rows and inserts the new ones.

Two good decisions to talk about:

- It deletes old rows **only if the GA4 call worked**, and only for months that came back with data. An API failure does not erase good data.
- Errors are caught and logged for each hotel, so one bad hotel is not meant to stop the others.

One risk to talk about: in the `top_ref_domain` part, the delete is committed **before** the insert ([line 146](../cogwheel_analytics/apps/celery_tasks/google_analytics.py#L146) and [line 183](../cogwheel_analytics/apps/celery_tasks/google_analytics.py#L183)). If the insert fails, those months stay empty until a later run succeeds.

**Say this:** "I would put the delete and insert in one transaction, or use an upsert, so we never have a moment with no data." Say it as an improvement, not as a complaint. The person who wrote it may be in the room.

### Example C: the same job delivered twice

Read the comment at the top of [core/celery.py](../cogwheel_analytics/core/celery.py#L36). Long jobs were delivered again by Redis, and clients could get duplicate emails. The team changed the queue settings **and** added a duplicate check in the job.

Lesson: never assume a job runs exactly once.

### When a job fails: your 7 steps

1. **Impact:** which clients, which dates, which data?
2. **Did it run?** Check the task history and the logs.
3. **Read the traceback from the bottom.** The last line is the error. Go up to the first line that is our code.
4. **Look at the input.** Did the source change a column, a date format or a token?
5. **Fix it and add a test** with the bad input.
6. **Run it again** for the missed dates only. First check that a second run is safe.
7. **Check the numbers, tell people, and add an alert** so we know first next time.

## 5. SQL practice

Use a free online PostgreSQL playground or a local test database. **Never practise on a company database.** These tables are small versions of our real ones.

```sql setup
CREATE TEMP TABLE hotel (id int PRIMARY KEY, name text, code text);
CREATE TEMP TABLE hotel_enterprise_link (hotel_id int, enterprise_id int);
CREATE TEMP TABLE visits_revenue (
    id int GENERATED BY DEFAULT AS IDENTITY (START WITH 100),
    hotel_id int, date date, visits int, booking int, revenue numeric
);

INSERT INTO hotel VALUES (1, 'Sea View', 'SEA'), (2, 'City Inn', 'CITY'), (3, 'Airport Lodge', 'AIR');
INSERT INTO hotel_enterprise_link VALUES (1, 10), (1, 20), (2, 10);
INSERT INTO visits_revenue (id, hotel_id, date, visits, booking, revenue) VALUES
    (1, 1, '2026-10-15', 1000, 20, 4000),
    (2, 1, '2026-11-15', 1200, 30, 6000),
    (3, 1, '2026-11-15', 1200, 30, 6000),
    (4, 2, '2026-10-15', 500, 5, 900),
    (5, 2, '2026-11-15', 400, 4, 700);
```

Do them in order, because exercise 3 changes the data.

**Exercise 1.** Total revenue for every hotel. Hotels with no data must show 0.

<details><summary>Answer</summary>

```sql
SELECT h.name, COALESCE(SUM(vr.revenue), 0) AS revenue
FROM hotel h
LEFT JOIN visits_revenue vr ON vr.hotel_id = h.id
GROUP BY h.id, h.name
ORDER BY revenue DESC;
```

Sea View 16000, City Inn 1600, Airport Lodge 0. An `INNER JOIN` would hide Airport Lodge. Sea View is too high because of a duplicate row.

</details>

**Exercise 2.** Find hotels with more than one row for the same date.

<details><summary>Answer</summary>

```sql
SELECT hotel_id, date, COUNT(*) AS copies
FROM visits_revenue
GROUP BY hotel_id, date
HAVING COUNT(*) > 1;
```

Hotel 1, 2026-11-15, 2 copies. `WHERE` filters rows before grouping. `HAVING` filters groups after it.

</details>

**Exercise 3.** Delete the duplicate safely and keep the lowest `id`.

<details><summary>Answer</summary>

```sql
BEGIN;

-- 1. Look first
SELECT * FROM (
    SELECT id, hotel_id, date,
           ROW_NUMBER() OVER (PARTITION BY hotel_id, date ORDER BY id) AS rn
    FROM visits_revenue
) ranked
WHERE rn > 1;

-- 2. Same logic, now delete
DELETE FROM visits_revenue
WHERE id IN (
    SELECT id FROM (
        SELECT id, ROW_NUMBER() OVER (PARTITION BY hotel_id, date ORDER BY id) AS rn
        FROM visits_revenue
    ) ranked
    WHERE rn > 1
);

-- 3. It must say DELETE 1. If not: ROLLBACK;
COMMIT;
```

</details>

**Exercise 4.** Stop duplicates forever, then insert or update one row (upsert).

<details><summary>Answer</summary>

```sql
CREATE UNIQUE INDEX uq_visits_revenue_hotel_date ON visits_revenue (hotel_id, date);

INSERT INTO visits_revenue (hotel_id, date, visits, booking, revenue)
VALUES (2, '2026-11-15', 450, 6, 1100)
ON CONFLICT (hotel_id, date) DO UPDATE
SET visits = EXCLUDED.visits, booking = EXCLUDED.booking, revenue = EXCLUDED.revenue;
```

`EXCLUDED` is the new row you tried to insert. Our new `visits_revenue` table has the same unique rule. See the real upsert helper in [sqlalchemy_upsert.py](src/core/utils/sqlalchemy_upsert.py).

</details>

**Exercise 5.** Show each month's revenue and the change from the month before.

<details><summary>Answer</summary>

```sql
SELECT hotel_id, date, revenue,
       revenue - LAG(revenue) OVER (PARTITION BY hotel_id ORDER BY date) AS change
FROM visits_revenue
ORDER BY hotel_id, date;
```

Hotel 1 is +2000. Hotel 2 is +200. The first month is `NULL` because nothing comes before it.

</details>

**Exercise 6.** This query has no duplicate rows, but Sea View's revenue is doubled. Why?

```sql
SELECT h.name, SUM(vr.revenue) AS revenue
FROM hotel h
JOIN visits_revenue vr ON vr.hotel_id = h.id
JOIN hotel_enterprise_link hel ON hel.hotel_id = h.id
GROUP BY h.name;
```

<details><summary>Answer</summary>

Sea View belongs to **two** enterprises, so the join repeats each of its rows twice. It shows 20000, not 10000. This is called join fan-out. If you only need to check that a link exists, use `EXISTS`:

```sql
SELECT h.name, SUM(vr.revenue) AS revenue
FROM hotel h
JOIN visits_revenue vr ON vr.hotel_id = h.id
WHERE EXISTS (SELECT 1 FROM hotel_enterprise_link hel WHERE hel.hotel_id = h.id)
GROUP BY h.name;
```

`SUM(DISTINCT revenue)` is a wrong fix. It removes real months that have the same value.

</details>

**Exercise 7.** Use a CTE to find hotels with more than 5000 total revenue, with their conversion rate (bookings / visits).

<details><summary>Answer</summary>

```sql
WITH totals AS (
    SELECT hotel_id, SUM(revenue) AS revenue, SUM(booking) AS booking, SUM(visits) AS visits
    FROM visits_revenue
    GROUP BY hotel_id
)
SELECT h.name, t.revenue, ROUND(100.0 * t.booking / NULLIF(t.visits, 0), 2) AS conversion_pct
FROM totals t
JOIN hotel h ON h.id = t.hotel_id
WHERE t.revenue > 5000;
```

Sea View, 10000, 2.27. `NULLIF` avoids division by zero. Add up first, then divide. Do not average the monthly percentages.

</details>

**Slow query?** Run `EXPLAIN ANALYZE`. On a big table, look for a `Seq Scan` that reads many rows to return few. An index on the filter or join columns may help. Indexes make reads faster and writes a little slower.

**Real queries to read:** [ROW_NUMBER with a CTE](../cogwheel_analytics/apps/api/demodata/demo_facebook_page.py#L62), and joins with GROUP BY in [location_type.py](../cogwheel_analytics/apps/crud/location_type.py).

## 6. Python practice: fix the broken script

A client changed their file, and last night's job failed. The new file has a renamed column, two date formats, an empty revenue and a repeated row.

```python broken
import csv
import io

FILE = """Hotel Code,Date,Total Revenue
SEA,2026-11-01,"1,200.50"
SEA,02/11/2026,900
SEA,02/11/2026,900
CITY,2026-11-01,
,2026-11-01,300
"""

rows = []
for row in csv.DictReader(io.StringIO(FILE)):
    rows.append({"code": row["Hotel Code"], "date": row["Date"], "revenue": float(row["Revenue"])})
print(rows)
```

It fails with `KeyError: 'Revenue'`. Before you fix it, decide:

- Is empty revenue `0` or unknown?
- Is `02/11/2026` 2 November or 11 February?
- What do we do with a row that has no hotel code?

<details><summary>Answer</summary>

```python fixed
import csv
import io
import logging
from datetime import date, datetime

logger = logging.getLogger(__name__)

FILE = """Hotel Code,Date,Total Revenue
SEA,2026-11-01,"1,200.50"
SEA,02/11/2026,900
SEA,02/11/2026,900
CITY,2026-11-01,
,2026-11-01,300
"""

REVENUE_COLUMNS = ("Revenue", "Total Revenue")
DATE_FORMATS = ("%Y-%m-%d", "%d/%m/%Y")  # the client confirmed day first


def find_column(columns: list[str], names: tuple[str, ...]) -> str:
    for name in names:
        if name in columns:
            return name
    raise ValueError(f"None of {names} found. The file has {columns}")


def parse_date(value: str) -> date:
    for date_format in DATE_FORMATS:
        try:
            return datetime.strptime(value.strip(), date_format).date()
        except ValueError:
            continue
    raise ValueError(f"Unknown date: {value!r}")


def parse_revenue(value: str) -> float | None:
    value = value.replace(",", "").strip()
    return float(value) if value else None  # empty means unknown, not 0


def clean(text: str) -> list[dict]:
    reader = csv.DictReader(io.StringIO(text))
    revenue_column = find_column(list(reader.fieldnames or []), REVENUE_COLUMNS)
    result = {}
    for line, row in enumerate(reader, start=2):
        code = row["Hotel Code"].strip()
        if not code:
            logger.warning("Line %s skipped: no hotel code", line)
            continue
        day = parse_date(row["Date"])
        # Same hotel and date: the last row wins, so there are no duplicates
        result[(code, day)] = {"code": code, "date": day, "revenue": parse_revenue(row[revenue_column])}
    return list(result.values())


for item in clean(FILE):
    print(item)
```

You get 3 rows: two for SEA and one for CITY with `None`.

- An unknown column **stops** the job with a clear message. Wrong numbers are worse than a failed job.
- A skipped row is **logged**, never hidden.
- Real money should use `Decimal`, not `float`.

</details>

**In pandas, the same ideas are:** `df.rename(columns=...)`, `pd.to_datetime(...)`, `df.drop_duplicates(...)`, `df.dropna(...)`, `df.fillna(0)`, `df.groupby(...).sum()`. Be careful with `fillna(0)`: it turns "we do not know" into "zero".

Real pandas code: [channel_mix_crud.py](../cogwheel_analytics/apps/crud/channel_mix_crud.py#L60).

## 7. Hotel and marketing terms

| Term | Meaning | Example |
|---|---|---|
| Occupancy | Rooms sold / rooms available | 80 / 100 = 80% |
| ADR | Room revenue / rooms sold | $8,000 / 80 = $100 |
| RevPAR | Room revenue / rooms available, or ADR × occupancy | $8,000 / 100 = $80 |
| ROAS | Ad revenue / ad cost | $5,000 / $1,000 = 5 |
| CTR | Clicks / impressions | 50 / 1,000 = 5% |
| CPC | Ad cost / clicks | $100 / 50 = $2 |
| Conversion rate | Bookings / visits | 20 / 1,000 = 2% |
| OTA | Booking.com, Expedia. The hotel pays commission | |
| Direct | Hotel's own website or phone. No OTA commission | |
| Channel mix | Share of bookings or revenue by channel | OTA 40%, web 35% |

**Why do GA4 and Google Ads show different numbers?** They give credit for a sale in different ways, may count it on different days (click day or sale day), can use different timezones, and lose some data when users refuse cookies. A small difference is normal. A sudden change is worth checking.

## 8. Build one FastAPI endpoint

Do this in a new folder, not in a company repo. Install with `pip install "fastapi[standard]"`, save it as `main.py`, run `fastapi dev main.py`, and open `http://127.0.0.1:8000/docs`.

```python api
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Query
from pydantic import BaseModel, Field

app = FastAPI()
hotels: dict[int, dict] = {}


class HotelCreate(BaseModel):
    name: str = Field(min_length=1, max_length=255)
    code: str = Field(min_length=2, max_length=10)


class Hotel(HotelCreate):
    id: int


def current_user(authorization: Annotated[str | None, Header()] = None) -> str:
    if authorization != "Bearer practice-token":  # practice only: a real app verifies a JWT
        raise HTTPException(status_code=401, detail="Please log in.")
    return "demo user"


User = Annotated[str, Depends(current_user)]


@app.post("/hotels", status_code=201)
async def create_hotel(data: HotelCreate, user: User) -> Hotel:
    if any(h["code"].lower() == data.code.lower() for h in hotels.values()):
        raise HTTPException(status_code=409, detail="This code is already used.")
    hotel_id = len(hotels) + 1
    hotels[hotel_id] = {"id": hotel_id, **data.model_dump()}
    return Hotel(**hotels[hotel_id])


@app.get("/hotels")
async def list_hotels(
    user: User,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    offset: Annotated[int, Query(ge=0)] = 0,
) -> list[Hotel]:
    return [Hotel(**h) for h in list(hotels.values())[offset : offset + limit]]
```

Then, without help:

1. Add `GET /hotels/{hotel_id}` that returns 404 when missing.
2. Send an empty name and read the 422 response.
3. Remove the token and see the 401.
4. Split it into route, service and repository, like the new architecture.

## 9. Your five stories

Fill these in with **your real facts**. Do not guess a number. If you did not measure it, say what changed instead.

Use this shape, 2 minutes each: **Problem → My decision → Tradeoff → Result → What I learned**

| Story | Shows | Points to cover |
|---|---|---|
| Angular 19 to 20 and PrimeNG upgrade | Technical ownership | How you reduced risk, how you tested, what broke |
| `switchMap` to `concatMap` bug | Deep RxJS | `switchMap` cancels the previous request, `concatMap` keeps all in order. When is each one right? |
| Channel Mix CSV export 504 | Cross-stack thinking | Why it timed out, why a background job, what the user sees while waiting. Say clearly if it is a proposal or already built |
| Running releases as the only frontend developer | Responsibility | Your checklist, how you handled problems |
| Walking through large PRs with the author | Leadership | How the other person improved |

Notes:

- Upgrade:
- RxJS:
- Export:
- Releases:
- Reviews:

Prepare one more: **a mistake you made**, how you fixed it, and what you changed after.

## 10. Angular and leadership

Our analytics frontend uses Angular 20, PrimeNG 20, RxJS 7.8 and ApexCharts.

| Question | Main points |
|---|---|
| Signals or RxJS? | Signals for state on the screen. RxJS for events over time: HTTP, search, cancel, retry |
| `switchMap`, `concatMap`, `mergeMap`, `exhaustMap`? | Latest only, in order, all together, ignore new ones while busy (save button) |
| How does `OnPush` help? | Angular checks the component only when an input changes, an event fires, or a signal or `async` pipe updates |
| How do you prevent memory leaks? | `takeUntilDestroyed`, `async` pipe, clean up charts and listeners |
| 50,000 rows are slow | Measure first. Page and filter on the server, then virtual scroll, `track` and `OnPush` |
| When do you add a state library? | When many screens change the same state. Before that, a service with signals is enough |
| What do you test? | Business logic, data mapping, RxJS timing, main user flows. Not library code |

**Your first 90 days if you get the role:**

- **Month 1:** listen, measure the slow screens and repeated bugs, write down the current patterns.
- **Month 2:** agree on short standards with the team, put what you can into lint and CI, and add one example feature.
- **Month 3:** move old screens step by step, agree on API contracts before coding, and check whether bugs went down.

**A good review comment** says the problem, the reason and a suggestion: "This subscription stays open after the page closes, so it can leak memory. Could we use `takeUntilDestroyed`?"

**API contract before coding:** agree on the URL, fields, types, null values, errors, paging, sorting, and who can use it.

## 11. Mock interview

Answer out loud, 2 minutes each, before you open the hints.

1. Tell me about yourself and why you want this role.
2. A client says revenue is doubled on the dashboard. What do you do?
3. Last night's job failed because a source renamed a column. What do you do?
4. What happens from a button click in Angular until the data is saved?
5. How do you safely change 200 rows in production?
6. What is idempotency? Give a real example.
7. What is the difference between 401 and 403?
8. How would you set frontend standards for a team that has none?
9. A 50,000 row dashboard is slow. Where do you start?
10. A developer does not agree with your review. What do you do?
11. The backend is not ready and the deadline is close. What do you do?
12. Your background is frontend. How will you handle the backend work?

<details><summary>Hints</summary>

1. Now, past, why this role. Use one strong result.
2. Find one hotel and one date. Compare API and screen. If the API is wrong, look for duplicate rows, a join fan-out, or a file loaded twice. Fix the cause, then clean the data.
3. The 7 steps in section 4.
4. The flow in section 2, plus the interceptor.
5. Get approval and a backup of those rows. `BEGIN`, `SELECT` with the same `WHERE`, `UPDATE`, check it says 200, then `COMMIT` or `ROLLBACK`. Test on staging first.
6. Example A in section 4.
7. The table in section 3.
8. Listen first, agree on a few rules, automate them, show an example, improve old code step by step.
9. Measure: is it the network, the data work or the rendering? Then fix the biggest one.
10. Ask for their reason. Use facts and team standards, not rank. If it is only taste, let it go.
11. Agree on the contract, use mock data, raise the risk early, and build a simple endpoint if the backend team agrees.
12. See below.

</details>

**Answer for question 12, change it to be true for you:**

> "My strength is frontend. I worked with Node for one year, so I know APIs, databases and SQL joins. To prepare, I followed a request through our new FastAPI code and studied the scheduled jobs in the old system. I can read and debug this code, and make small changes with a backend review. For bigger backend changes, I would work with the backend team while I learn."

This is honest and strong. If you do not know something, say: "I have not done that yet. This is how I would find out."

## 12. Salary increment

The interview proves your value. Prepare the money talk separately.

1. **Collect proof:** releases you ran, upgrades, bugs you closed, people you helped. Use ClickUp and GitHub for real numbers.
2. **Research:** find the current range for senior frontend and full-stack roles in Dhaka, and for remote roles. Ask people you trust.
3. **Choose three numbers:** your target, a fair number, and your minimum. Keep the minimum private.
4. **Let them talk about money first** if you can. Wait until they show they want you.
5. **Link it to the role:** this job adds frontend leadership, database work, Python scripts and scheduled jobs.

> "I am excited about this role. It includes frontend leadership and also backend and data work. Based on that and on my results here, I am looking for [target]. Is that possible?"

Then stop talking and wait.

If they say no: "What do I need to show, and when can we review it?" Ask for the answer in writing.

### Questions to ask them

- The post says "Remote" but also 3 office days a week. Which one is right for this role?
- What does "partial US hours" mean in daily hours?
- How much of the week is frontend, and how much is data and backend work?
- Who supports me when a night job fails?
- What would make you say after 6 months that this was the right choice?

## Safety rules

- Only read code while you prepare. Do not run the new app locally without asking a backend teammate, because it can write to the old database.
- Never practise `UPDATE` or `DELETE` on a company database.
- Do not commit this file to the repo.
