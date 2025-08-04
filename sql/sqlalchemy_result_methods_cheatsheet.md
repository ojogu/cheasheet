# SQLAlchemy Result Methods Cheatsheet

## Overview
When you execute a SQLAlchemy query, you get a `Result` object that has various methods to extract data. Each method has different behavior for handling zero, one, or multiple rows.

## Result Methods Comparison

| Method | Returns | 0 Rows | 1 Row | >1 Rows | Use Case |
|--------|---------|--------|-------|---------|----------|
| `scalar_one_or_none()` | Scalar or None | None | Scalar value | **Raises Exception** | Single value that may not exist |
| `scalar_one()` | Scalar | **Raises Exception** | Scalar value | **Raises Exception** | Single value that must exist |
| `scalar()` | Scalar or None | None | Scalar value | First row only | Single value, ignore extras |
| `fetchone()` | Row or None | None | Row object | First row only | Full row that may not exist |
| `fetchall()` | List of Rows | Empty list | List with 1 row | List with all rows | All rows |
| `fetchmany(size)` | List of Rows | Empty list | List with rows | List with `size` rows | Limited number of rows |
| `first()` | Row or None | None | Row object | First row only | First row, ignore extras |
| `one_or_none()` | Row or None | None | Row object | **Raises Exception** | Single row that may not exist |
| `one()` | Row | **Raises Exception** | Row object | **Raises Exception** | Single row that must exist |

## Detailed Method Explanations

### Scalar Methods (Extract Single Values)

#### `scalar_one_or_none()`
**Returns:** Single value or `None`  
**Strict:** Raises exception if multiple rows found

```python
# Get user's age (may not exist)
stmt = select(users.c.age).where(users.c.id == 999)
result = conn.execute(stmt)
age = result.scalar_one_or_none()  # Returns None if user doesn't exist

# Count queries (always returns a value)
stmt = select(sa.func.count(users.c.id))
count = conn.execute(stmt).scalar_one_or_none()  # Returns count, never None

# Will raise MultipleResultsFound if query returns multiple rows
stmt = select(users.c.id).where(users.c.email.like('%@gmail.com'))
user_id = conn.execute(stmt).scalar_one_or_none()  # Exception if multiple Gmail users
```

#### `scalar_one()`
**Returns:** Single value  
**Strict:** Raises exception if 0 or multiple rows found

```python
# Get user's email (must exist)
stmt = select(users.c.email).where(users.c.id == 1)
email = conn.execute(stmt).scalar_one()  # Raises if user doesn't exist

# Aggregate functions (safe to use)
stmt = select(sa.func.max(orders.c.total))
max_total = conn.execute(stmt).scalar_one()  # Safe, aggregates always return 1 row

# Will raise NoResultFound if no rows, MultipleResultsFound if multiple rows
```

#### `scalar()`
**Returns:** Single value or `None`  
**Lenient:** Takes first value, ignores extra rows

```python
# Get any admin user's ID (don't care if multiple)
stmt = select(users.c.id).where(users.c.role == 'admin')
admin_id = conn.execute(stmt).scalar()  # Returns first admin's ID or None

# Safe for any query
stmt = select(users.c.username).where(users.c.active == True)
first_username = conn.execute(stmt).scalar()  # First active user or None
```

### Row Methods (Extract Full Rows)

#### `fetchone()`
**Returns:** Row object or `None`  
**Lenient:** Takes first row, ignores extra rows

```python
# Get user details (may not exist)
stmt = select(users).where(users.c.id == 1)
result = conn.execute(stmt)
user_row = result.fetchone()

if user_row:
    print(f"User: {user_row.username}, Email: {user_row.email}")
    # Or access by index: user_row[1], user_row[2]
else:
    print("User not found")

# Always returns Row object or None, never raises
```

#### `fetchall()`
**Returns:** List of Row objects  
**Gets:** All remaining rows

```python
# Get all users
stmt = select(users)
result = conn.execute(stmt)
all_users = result.fetchall()  # List of Row objects

for user in all_users:
    print(f"{user.id}: {user.username}")

# Empty list if no rows, never None
print(f"Found {len(all_users)} users")
```

#### `fetchmany(size)`
**Returns:** List of Row objects  
**Gets:** Up to `size` rows

```python
# Process users in batches
stmt = select(users)
result = conn.execute(stmt)

while True:
    batch = result.fetchmany(100)  # Get 100 rows at a time
    if not batch:
        break
    
    for user in batch:
        process_user(user)
```

#### `first()`
**Returns:** Row object or `None`  
**Lenient:** Takes first row, ignores extra rows

```python
# Get any active user
stmt = select(users).where(users.c.active == True)
result = conn.execute(stmt)
user = result.first()  # First active user or None

# Equivalent to fetchone() but more semantic
```

#### `one_or_none()`
**Returns:** Row object or `None`  
**Strict:** Raises exception if multiple rows found

```python
# Get user by unique email
stmt = select(users).where(users.c.email == 'john@example.com')
result = conn.execute(stmt)
user = result.one_or_none()  # User row or None

# Raises MultipleResultsFound if multiple users have same email
```

#### `one()`
**Returns:** Row object  
**Strict:** Raises exception if 0 or multiple rows found

```python
# Get user that must exist and be unique
stmt = select(users).where(users.c.id == 1)
result = conn.execute(stmt)
user = result.one()  # Must return exactly one user

# Raises NoResultFound if no user, MultipleResultsFound if somehow multiple
```

## Common Patterns and Examples

### Checking if Record Exists
```python
# Method 1: Using scalar_one_or_none
stmt = select(users.c.id).where(users.c.username == 'john')
user_id = conn.execute(stmt).scalar_one_or_none()
exists = user_id is not None

# Method 2: Using one_or_none
stmt = select(users).where(users.c.username == 'john')
user = conn.execute(stmt).one_or_none()
exists = user is not None

# Method 3: Using EXISTS (most efficient)
from sqlalchemy import exists
stmt = select(exists().where(users.c.username == 'john'))
exists = conn.execute(stmt).scalar()
```

### Getting Single Values Safely
```python
# Safe aggregate queries
total_users = conn.execute(select(sa.func.count(users.c.id))).scalar_one()
avg_age = conn.execute(select(sa.func.avg(users.c.age))).scalar_one_or_none()
max_salary = conn.execute(select(sa.func.max(employees.c.salary))).scalar()

# Safe single value queries
admin_count = conn.execute(
    select(sa.func.count(users.c.id)).where(users.c.role == 'admin')
).scalar_one()

latest_login = conn.execute(
    select(sa.func.max(users.c.last_login)).where(users.c.active == True)
).scalar_one_or_none()
```

### Processing Multiple Rows
```python
# Process all rows
stmt = select(users).where(users.c.active == True)
result = conn.execute(stmt)

# Option 1: fetchall() - load all into memory
all_users = result.fetchall()
for user in all_users:
    send_newsletter(user.email)

# Option 2: Iterate directly (memory efficient)
result = conn.execute(stmt)
for user in result:
    send_newsletter(user.email)

# Option 3: fetchmany() - batch processing
result = conn.execute(stmt)
while True:
    batch = result.fetchmany(100)
    if not batch:
        break
    process_user_batch(batch)
```

## Exception Handling

```python
from sqlalchemy.exc import NoResultFound, MultipleResultsFound

# Handle strict methods
try:
    user = conn.execute(
        select(users).where(users.c.email == email)
    ).one()
    return user
except NoResultFound:
    raise ValueError("User not found")
except MultipleResultsFound:
    raise ValueError("Multiple users found with same email")

# Handle scalar methods
try:
    user_id = conn.execute(
        select(users.c.id).where(users.c.username == username)
    ).scalar_one()
    return user_id
except NoResultFound:
    return None
except MultipleResultsFound:
    logger.warning(f"Multiple users found with username: {username}")
    return None
```

## Method Selection Guide

### Use `scalar_one_or_none()` when:
- Getting a single value that may not exist
- You want to ensure at most one result
- Working with nullable aggregates

### Use `scalar_one()` when:
- Getting a single value that must exist
- Working with non-nullable aggregates
- You want strict validation

### Use `scalar()` when:
- Getting a single value and don't care about extras
- Working with queries that might return multiple rows
- Need lenient behavior

### Use `fetchone()` when:
- Getting a full row that may not exist
- Need lenient behavior with multiple potential results
- Processing results one at a time

### Use `fetchall()` when:
- Need all results at once
- Working with small to medium result sets
- Results will fit comfortably in memory

### Use streaming methods when:
- Processing large result sets
- Memory usage is a concern
- Need to process results incrementally

## Performance Considerations

- **Scalar methods** are faster for single values (no row object creation)
- **fetchone()** is memory efficient for single rows
- **fetchall()** loads everything into memory at once
- **Iteration** and **fetchmany()** are memory efficient for large result sets
- **Strict methods** (`one()`, `scalar_one()`) have additional validation overhead