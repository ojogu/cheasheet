# SQLAlchemy Core Cheatsheet - Beginner to Advanced


## Table of Contents
- [Installation & Setup](#installation--setup)
- [Basic Connection](#basic-connection)
- [Table Definition](#table-definition)
- [Basic Queries](#basic-queries)
- [Insert Operations](#insert-operations)
- [Update Operations](#update-operations)
- [Delete Operations](#delete-operations)
- [Joins](#joins)
- [Subqueries & CTEs](#subqueries--ctes)
- [Aggregations & Grouping](#aggregations--grouping)
- [Window Functions](#window-functions)
- [Transactions](#transactions)
- [Connection Pooling](#connection-pooling)
- [Advanced Features](#advanced-features)

## Installation & Setup

```bash
pip install sqlalchemy
# For specific databases
pip install psycopg2-binary  # PostgreSQL
pip install pymysql          # MySQL
pip install cx_Oracle        # Oracle
```

```python
import sqlalchemy as sa
from sqlalchemy import create_engine, MetaData, Table, Column
from sqlalchemy import Integer, String, DateTime, Boolean, Text, Float
from sqlalchemy.sql import select, insert, update, delete
```

## Basic Connection

```python
# Database URLs
DATABASE_URLS = {
    'sqlite': 'sqlite:///example.db',
    'postgresql': 'postgresql://user:password@localhost/dbname',
    'mysql': 'mysql+pymysql://user:password@localhost/dbname',
    'oracle': 'oracle+cx_oracle://user:password@localhost:1521/dbname'
}

# Create engine
engine = create_engine('sqlite:///example.db', echo=True)  # echo=True for SQL logging

# Get connection
conn = engine.connect()

# Context manager (recommended)
with engine.connect() as conn:
    result = conn.execute(sa.text("SELECT 1"))
```

## Table Definition

```python
metadata = MetaData()

# Define table
users = Table('users', metadata,
    Column('id', Integer, primary_key=True),
    Column('username', String(50), unique=True, nullable=False),
    Column('email', String(100), unique=True),
    Column('age', Integer),
    Column('created_at', DateTime, default=sa.func.now()),
    Column('is_active', Boolean, default=True)
)

orders = Table('orders', metadata,
    Column('id', Integer, primary_key=True),
    Column('user_id', Integer, sa.ForeignKey('users.id')),
    Column('total', Float),
    Column('status', String(20), default='pending')
)

# Create tables
metadata.create_all(engine)

# Reflect existing tables
metadata_reflected = MetaData()
users_reflected = Table('users', metadata_reflected, autoload_with=engine)
```

## Basic Queries

```python
# SELECT all
stmt = select(users)
result = conn.execute(stmt)
rows = result.fetchall()

# SELECT specific columns
stmt = select(users.c.username, users.c.email)
result = conn.execute(stmt)

# SELECT with WHERE
stmt = select(users).where(users.c.age > 18)
stmt = select(users).where(users.c.username == 'john')
stmt = select(users).where(users.c.email.like('%@gmail.com'))

# Multiple conditions
stmt = select(users).where(
    (users.c.age > 18) & (users.c.is_active == True)
)
stmt = select(users).where(
    users.c.age.between(18, 65)
)
stmt = select(users).where(
    users.c.username.in_(['john', 'jane', 'bob'])
)

# ORDER BY
stmt = select(users).order_by(users.c.created_at.desc())
stmt = select(users).order_by(users.c.age, users.c.username.desc())

# LIMIT and OFFSET
stmt = select(users).limit(10).offset(20)

# DISTINCT
stmt = select(users.c.age).distinct()
```

## Insert Operations

```python
# Single insert
stmt = insert(users).values(
    username='john',
    email='john@example.com',
    age=25
)
result = conn.execute(stmt)
user_id = result.inserted_primary_key[0]

# Multiple insert
stmt = insert(users)
conn.execute(stmt, [
    {'username': 'alice', 'email': 'alice@example.com', 'age': 30},
    {'username': 'bob', 'email': 'bob@example.com', 'age': 25}
])

# Insert with returning (PostgreSQL, SQL Server)
stmt = insert(users).values(username='jane').returning(users.c.id)
result = conn.execute(stmt)
new_id = result.scalar()

# Insert or ignore/update (MySQL, SQLite)
from sqlalchemy.dialects.sqlite import insert as sqlite_insert
stmt = sqlite_insert(users).values(username='john', email='john@new.com')
stmt = stmt.on_conflict_do_update(
    index_elements=['username'],
    set_=dict(email=stmt.excluded.email)
)
```

## Update Operations

```python
# Basic update
stmt = update(users).where(users.c.id == 1).values(age=26)
conn.execute(stmt)

# Update multiple columns
stmt = update(users).where(users.c.username == 'john').values(
    email='john.new@example.com',
    age=27
)

# Update with expressions
stmt = update(users).values(age=users.c.age + 1)

# Conditional update
stmt = update(users).where(users.c.age < 18).values(is_active=False)

# Update with returning
stmt = update(users).where(users.c.id == 1).values(age=30).returning(users.c.username)
```

## Delete Operations

```python
# Basic delete
stmt = delete(users).where(users.c.id == 1)
conn.execute(stmt)

# Delete with conditions
stmt = delete(users).where(users.c.is_active == False)
stmt = delete(users).where(users.c.created_at < '2023-01-01')

# Delete all (be careful!)
stmt = delete(users)
```

## Joins

```python
# INNER JOIN
stmt = select(users.c.username, orders.c.total).select_from(
    users.join(orders, users.c.id == orders.c.user_id)
)

# LEFT JOIN
stmt = select(users.c.username, orders.c.total).select_from(
    users.outerjoin(orders)
)

# Multiple joins
products = Table('products', metadata, autoload_with=engine)
order_items = Table('order_items', metadata, autoload_with=engine)

stmt = select(
    users.c.username,
    orders.c.total,
    products.c.name
).select_from(
    users
    .join(orders)
    .join(order_items, orders.c.id == order_items.c.order_id)
    .join(products, order_items.c.product_id == products.c.id)
)

# Self join
managers = users.alias('managers')
stmt = select(users.c.username, managers.c.username.label('manager_name')).select_from(
    users.join(managers, users.c.manager_id == managers.c.id)
)
```

## Subqueries & CTEs

```python
# Subquery
subq = select(orders.c.user_id).where(orders.c.total > 100).scalar_subquery()
stmt = select(users).where(users.c.id.in_(subq))

# Correlated subquery
subq = select(sa.func.count()).select_from(orders).where(orders.c.user_id == users.c.id)
stmt = select(users.c.username, subq.label('order_count'))

# EXISTS
subq = select(orders.c.id).where(orders.c.user_id == users.c.id)
stmt = select(users).where(subq.exists())

# Common Table Expressions (CTEs)
high_value_orders = select(orders).where(orders.c.total > 1000).cte('high_value_orders')
stmt = select(
    users.c.username,
    high_value_orders.c.total
).select_from(
    users.join(high_value_orders, users.c.id == high_value_orders.c.user_id)
)

# Recursive CTE
def get_org_hierarchy():
    # Base case
    base = select(employees.c.id, employees.c.name, employees.c.manager_id).where(
        employees.c.manager_id.is_(None)
    ).cte('hierarchy', recursive=True)
    
    # Recursive case
    recursive_part = select(
        employees.c.id,
        employees.c.name,
        employees.c.manager_id
    ).where(employees.c.manager_id == base.c.id)
    
    hierarchy = base.union_all(recursive_part)
    return select(hierarchy)
```

## Aggregations & Grouping

```python
# Basic aggregations
stmt = select(sa.func.count(users.c.id))
stmt = select(sa.func.avg(users.c.age))
stmt = select(sa.func.sum(orders.c.total))
stmt = select(sa.func.max(orders.c.created_at))

# GROUP BY
stmt = select(
    users.c.age,
    sa.func.count(users.c.id).label('count')
).group_by(users.c.age)

# Multiple grouping columns
stmt = select(
    orders.c.status,
    sa.func.extract('month', orders.c.created_at).label('month'),
    sa.func.sum(orders.c.total).label('total_sales')
).group_by(orders.c.status, sa.func.extract('month', orders.c.created_at))

# HAVING
stmt = select(
    users.c.age,
    sa.func.count(users.c.id).label('count')
).group_by(users.c.age).having(sa.func.count(users.c.id) > 5)

# Complex aggregation with joins
stmt = select(
    users.c.username,
    sa.func.count(orders.c.id).label('order_count'),
    sa.func.coalesce(sa.func.sum(orders.c.total), 0).label('total_spent')
).select_from(
    users.outerjoin(orders)
).group_by(users.c.id, users.c.username)
```

## Window Functions

```python
# ROW_NUMBER
stmt = select(
    users.c.username,
    users.c.age,
    sa.func.row_number().over(order_by=users.c.age.desc()).label('rank')
)

# RANK and DENSE_RANK
stmt = select(
    orders.c.user_id,
    orders.c.total,
    sa.func.rank().over(
        partition_by=orders.c.user_id,
        order_by=orders.c.total.desc()
    ).label('order_rank')
)

# LAG and LEAD
stmt = select(
    orders.c.id,
    orders.c.total,
    sa.func.lag(orders.c.total, 1).over(
        partition_by=orders.c.user_id,
        order_by=orders.c.created_at
    ).label('previous_order_total')
)

# SUM with window frame
stmt = select(
    orders.c.id,
    orders.c.total,
    sa.func.sum(orders.c.total).over(
        partition_by=orders.c.user_id,
        order_by=orders.c.created_at,
        rows=(None, 0)  # Running total
    ).label('running_total')
)

# NTILE
stmt = select(
    users.c.username,
    users.c.age,
    sa.func.ntile(4).over(order_by=users.c.age).label('quartile')
)
```

## Transactions

```python
# Basic transaction
with engine.begin() as conn:
    conn.execute(insert(users).values(username='alice'))
    conn.execute(insert(orders).values(user_id=1, total=100))
    # Automatically commits if no exception

# Manual transaction control
conn = engine.connect()
trans = conn.begin()
try:
    conn.execute(insert(users).values(username='bob'))
    result = conn.execute(insert(orders).values(user_id=2, total=200))
    trans.commit()
except Exception:
    trans.rollback()
    raise
finally:
    conn.close()

# Savepoints
with engine.begin() as conn:
    conn.execute(insert(users).values(username='charlie'))
    
    savepoint = conn.begin_nested()  # Savepoint
    try:
        conn.execute(insert(orders).values(user_id=999, total=300))  # Invalid user_id
        savepoint.commit()
    except Exception:
        savepoint.rollback()
    
    # Main transaction continues
    conn.execute(insert(users).values(username='diana'))
```

## Connection Pooling

```python
from sqlalchemy.pool import QueuePool, StaticPool

# Custom pool configuration
engine = create_engine(
    'postgresql://user:pass@localhost/db',
    poolclass=QueuePool,
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,  # Validate connections
    pool_recycle=3600    # Recycle connections after 1 hour
)

# Pool events
from sqlalchemy import event

@event.listens_for(engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    if 'sqlite' in str(engine.url):
        cursor = dbapi_connection.cursor()
        cursor.execute("PRAGMA foreign_keys=ON")
        cursor.close()

# Connection info
with engine.connect() as conn:
    pool = engine.pool
    print(f"Pool size: {pool.size()}")
    print(f"Checked out connections: {pool.checkedout()}")
```

## Advanced Features

### Raw SQL with Parameters
```python
# Text queries with bound parameters
stmt = sa.text("SELECT * FROM users WHERE age > :min_age AND city = :city")
result = conn.execute(stmt, {"min_age": 18, "city": "New York"})

# Combining text with Core
stmt = select(users).where(sa.text("age > :min_age")).params(min_age=25)
```

### Custom Functions
```python
# Register custom function
from sqlalchemy.sql.functions import GenericFunction
from sqlalchemy.types import String

class md5(GenericFunction):
    type = String
    identifier = 'md5'

stmt = select(md5(users.c.email))
```

### Indexes and Constraints
```python
from sqlalchemy import Index, CheckConstraint, UniqueConstraint

# Create index
idx = Index('idx_user_email', users.c.email)
idx.create(engine)

# Table with constraints
constrained_table = Table('products', metadata,
    Column('id', Integer, primary_key=True),
    Column('name', String(100), nullable=False),
    Column('price', Float),
    Column('category_id', Integer),
    
    # Constraints
    CheckConstraint('price > 0', name='positive_price'),
    UniqueConstraint('name', 'category_id', name='unique_name_per_category'),
    Index('idx_category_price', 'category_id', 'price')
)
```

### Bulk Operations
```python
# Bulk insert (faster for large datasets)
conn.execute(
    users.insert(),
    [
        {'username': f'user{i}', 'email': f'user{i}@example.com'}
        for i in range(1000)
    ]
)

# Bulk update
from sqlalchemy.orm import Session
session = Session(engine)
session.bulk_update_mappings(User, [
    {'id': 1, 'age': 25},
    {'id': 2, 'age': 30}
])
```

### Reflection and Inspection
```python
from sqlalchemy import inspect

# Inspect database
inspector = inspect(engine)

# Get table names
table_names = inspector.get_table_names()

# Get table info
columns = inspector.get_columns('users')
primary_keys = inspector.get_pk_constraint('users')
foreign_keys = inspector.get_foreign_keys('users')
indexes = inspector.get_indexes('users')

# Reflect entire database
metadata_all = MetaData()
metadata_all.reflect(bind=engine)
```

### Type Conversion and Custom Types
```python
from sqlalchemy.types import TypeDecorator, String
import json

class JSONType(TypeDecorator):
    impl = String
    cache_ok = True
    
    def process_bind_param(self, value, dialect):
        if value is not None:
            return json.dumps(value)
        return value
    
    def process_result_value(self, value, dialect):
        if value is not None:
            return json.loads(value)
        return value

# Use custom type
settings_table = Table('user_settings', metadata,
    Column('id', Integer, primary_key=True),
    Column('user_id', Integer),
    Column('preferences', JSONType)
)
```

### Query Optimization Tips
```python
# Use indexes effectively
stmt = select(users).where(users.c.email == 'user@example.com')  # Index on email

# Limit columns in SELECT
stmt = select(users.c.id, users.c.username)  # Don't select all if not needed

# Use EXISTS instead of IN for better performance
subq = select(orders.c.id).where(orders.c.user_id == users.c.id)
stmt = select(users).where(subq.exists())

# Batch operations
user_ids = [1, 2, 3, 4, 5]
stmt = select(users).where(users.c.id.in_(user_ids))
```

## Common Patterns

### Pagination
```python
def paginate(stmt, page=1, per_page=20):
    offset = (page - 1) * per_page
    return stmt.limit(per_page).offset(offset)

stmt = select(users).order_by(users.c.id)
paginated = paginate(stmt, page=2, per_page=10)
```

### Search Functionality
```python
def search_users(search_term):
    return select(users).where(
        users.c.username.contains(search_term) |
        users.c.email.contains(search_term)
    )
```

### Audit Trail
```python
# Add audit columns to tables
audit_columns = [
    Column('created_at', DateTime, default=sa.func.now()),
    Column('updated_at', DateTime, default=sa.func.now(), onupdate=sa.func.now()),
    Column('created_by', String(50)),
    Column('updated_by', String(50))
]
```

This cheatsheet covers the essential SQLAlchemy Core concepts from basic database operations to advanced features like window functions, CTEs, and custom types. Use it as a reference for building robust database applications with SQLAlchemy Core.