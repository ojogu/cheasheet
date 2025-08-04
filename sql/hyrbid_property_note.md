

## The Two-Part System

When you define a hybrid property, you need **two separate implementations**:

1. **Python implementation** - for instance access
2. **SQL expression implementation** - for query context

### ❌ This Won't Work in SQL Context:

```python
class User(Base):
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    @hybrid_property
    def full_name(self):
        # This ONLY works for Python instances
        return f"{self.first_name} {self.last_name}"
    
    # Missing SQL expression!

# This will FAIL:
users = session.query(User).filter(
    User.full_name.like('%John%')  # ERROR! No SQL expression defined
).all()
```

### ✅ Correct Implementation:

```python
class User(Base):
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    @hybrid_property
    def full_name(self):
        """Python implementation - for instances"""
        return f"{self.first_name} {self.last_name}"
    
    @full_name.expression  # Must match the property name
    def full_name(cls):    # Note: 'cls' parameter, not 'self'
        """SQL implementation - for queries"""
        return func.concat(cls.first_name, ' ', cls.last_name)
```

## Key Points About the `.expression` Method:

### 1. **Naming Convention**
```python
@hybrid_property
def my_property(self):
    # Python implementation
    pass

@my_property.expression  # Must match exactly
def my_property(cls):    # Same name, but 'cls' parameter
    # SQL implementation
    pass
```

### 2. **Different Parameters**
```python
@hybrid_property
def full_name(self):     # 'self' - instance method
    return f"{self.first_name} {self.last_name}"

@full_name.expression
def full_name(cls):      # 'cls' - class method for SQL
    return func.concat(cls.first_name, ' ', cls.last_name)
```

### 3. **What Happens Without `.expression`**

```python
class User(Base):
    @hybrid_property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"
    
    # No @full_name.expression defined

# This works:
user = User(first_name="John", last_name="Doe")
print(user.full_name)  # "John Doe" - uses Python method

# This FAILS:
users = session.query(User).filter(
    User.full_name == "John Doe"  # AttributeError or SQL error
).all()
```

## Complete Examples

### Complex Hybrid Property
```python
class Product(Base):
    __tablename__ = 'products'
    
    price = Column(Numeric(10, 2))
    discount_percent = Column(Integer, default=0)
    
    @hybrid_property
    def discounted_price(self):
        """Python: Calculate discounted price"""
        if self.discount_percent:
            return self.price * (1 - self.discount_percent / 100)
        return self.price
    
    @discounted_price.expression
    def discounted_price(cls):
        """SQL: Calculate discounted price in database"""
        return cls.price * (1 - cls.discount_percent / 100.0)

# Both of these work:
product = Product(price=100, discount_percent=20)
print(product.discounted_price)  # 80.0 - uses Python method

products = session.query(Product).filter(
    Product.discounted_price < 50  # Uses SQL expression
).all()
```

### Date-based Hybrid Property
```python
from datetime import date
from sqlalchemy import func

class Employee(Base):
    __tablename__ = 'employees'
    
    birth_date = Column(Date)
    
    @hybrid_property
    def age(self):
        """Python: Calculate age"""
        if self.birth_date:
            return (date.today() - self.birth_date).days // 365
        return None
    
    @age.expression
    def age(cls):
        """SQL: Calculate age in database"""
        return func.extract(
            'year', 
            func.age(func.current_date(), cls.birth_date)
        )

# Both contexts work:
emp = Employee(birth_date=date(1990, 1, 1))
print(emp.age)  # 34 - Python calculation

employees = session.query(Employee).filter(
    Employee.age > 30  # SQL calculation
).all()
```

## Alternative: Hybrid Method

You can also create hybrid methods (not just properties):

```python
from sqlalchemy.ext.hybrid import hybrid_method

class User(Base):
    name = Column(String(100))
    
    @hybrid_method
    def name_matches(self, pattern):
        """Python: Check if name matches pattern"""
        return pattern.lower() in self.name.lower()
    
    @name_matches.expression
    def name_matches(cls, pattern):
        """SQL: Check if name matches pattern"""
        return func.lower(cls.name).contains(func.lower(pattern))

# Usage:
user = User(name="John Doe")
print(user.name_matches("john"))  # True - Python method

users = session.query(User).filter(
    User.name_matches("john")  # SQL expression
).all()
```

## Summary

- **@hybrid_property** alone = Python-only (won't work in queries)
- **@property_name.expression** = Required for SQL query support
- **Two implementations** = One for Python instances, one for SQL queries
- **Same name** = The `.expression` method must have the same name as the property
- **Different parameters** = `self` for Python, `cls` for SQL

You absolutely need both parts for full hybrid property functionality!

---

Great question — the distinction between `self` and `cls` in hybrid properties is very important.

---

### 🔁 Summary:

* `@hybrid_property`: used in **Python context** (e.g., `instance.is_expired`), so it uses `self`.
* `@hybrid_property.expression`: used in **SQLAlchemy query context** (e.g., `query.filter(YourModel.is_expired == True)`), so it uses `cls`.

----

### ✅ Why use `cls` in `.expression`?

In the `.expression` method, you're building a SQL expression against the **class**, not an instance. `cls` represents the model class (like `YourModel`), and it lets you access column definitions (like `cls.expires_at`) for SQL generation.

Example:

```python
# this uses the expression (SQL context)
session.query(YourModel).filter(YourModel.is_expired == True)
```

In this case, `YourModel.is_expired` resolves to:

```python
@is_expired.expression
def is_expired(cls):  # <== cls is YourModel here
    return func.now() > cls.expires_at
```

---

### ❌ If you used `self` in `.expression`, you'd get an error

Because there is no `self` (no instance), only the class is available during SQL compilation.

---

### ✅ Recap

| Context                  | Uses   | Access to                                   |
| ------------------------ | ------ | ------------------------------------------- |
| `.is_expired`            | `self` | instance data (Python)                      |
| `.is_expired.expression` | `cls`  | model class/columns (SQLAlchemy expression) |

---

Let me know if you'd like a visual example using actual queries.
