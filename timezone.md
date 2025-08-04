

### 🕰️ Python `datetime` Cheat Sheet: Offset-Naive vs Offset-Aware

---

## 📌 Definitions

| Term             | Description                                                              |
| ---------------- | ------------------------------------------------------------------------ |
| **Offset-Naive** | A `datetime` object **without** timezone (`tzinfo=None`)                 |
| **Offset-Aware** | A `datetime` object **with** timezone (`tzinfo` set, e.g., UTC or Lagos) |

---

## 🧪 Quick Examples

### Offset-Naive

```python
from datetime import datetime

naive_dt = datetime.now()
print(naive_dt)         # 2025-08-02 23:55:12.654321
print(naive_dt.tzinfo)  # None
```

### Offset-Aware (UTC)

```python
from datetime import datetime, timezone

aware_dt = datetime.now(timezone.utc)
print(aware_dt)         # 2025-08-02 22:55:12.654321+00:00
print(aware_dt.tzinfo)  # UTC
```

### Offset-Aware (Local timezone with `ZoneInfo`)

```python
from datetime import datetime
from zoneinfo import ZoneInfo  # Python 3.9+

lagos_dt = datetime.now(ZoneInfo("Africa/Lagos"))
print(lagos_dt)         # 2025-08-02 23:55:12.654321+01:00
```

---

## 🔁 Conversions

### Naive → Aware (UTC)

```python
from datetime import datetime, timezone

naive = datetime(2025, 8, 2, 12, 0)
aware = naive.replace(tzinfo=timezone.utc)
```

### Aware → UTC (convert timezone)

```python
aware_local = datetime.now(ZoneInfo("Africa/Lagos"))
aware_utc = aware_local.astimezone(timezone.utc)
```

---

## ⚠️ Comparison Rules

* ✅ Aware vs Aware → ✅ Allowed (if both have timezones)
* ❌ Naive vs Aware → ❌ TypeError

```python
from datetime import datetime, timezone

naive = datetime.now()
aware = datetime.now(timezone.utc)

# naive == aware   → ❌ TypeError
```

---

## 🗃️ SQLAlchemy & Timezones

### Recommended Setup for `DateTime` Columns

```python
from sqlalchemy import Column, DateTime, func

created_at = Column(DateTime(timezone=True), server_default=func.now())
```

* `timezone=True` ensures SQLAlchemy stores time **with timezone awareness**
* `func.now()`:

  * PostgreSQL → `CURRENT_TIMESTAMP` (timezone-aware if column is configured)
  * SQLite/MySQL → naive (be careful!)

### Fully Safe (Python side)

```python
from datetime import datetime, timezone

created_at = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
```

---

## 🧠 Summary Table

| Feature         | Offset-Naive               | Offset-Aware                 |
| --------------- | -------------------------- | ---------------------------- |
| Timezone info   | ❌ None                     | ✅ Yes (e.g., UTC, Lagos)     |
| `tzinfo` value  | `None`                     | `timezone.utc`, `ZoneInfo()` |
| Safe comparison | ❌ No (with aware datetime) | ✅ Yes                        |
| SQLAlchemy type | `DateTime(timezone=False)` | `DateTime(timezone=True)`    |

---

## ✅ Best Practices

* Always use **timezone-aware** datetimes for APIs, databases, and logs.
* Use `datetime.now(timezone.utc)` or `datetime.utcnow().replace(tzinfo=timezone.utc)`
* Use `zoneinfo.ZoneInfo("Your/Timezone")` instead of external libraries like `pytz`.

---


