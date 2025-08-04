# SQLAlchemy Properties & Hybrid Properties Cheat Sheet

## Overview

This cheat sheet covers SQLAlchemy's different property types for creating computed attributes on model classes.

## 📋 Quick Reference Table

| Feature | Column Property | Hybrid Property | Python Property | SQLAlchemy Events |
|---------|----------------|-----------------|-----------------|-------------------|
| **Purpose** | SQL-level computation | Dual Python/SQL computation | Data manipulation | Pre-storage transformation |
| **Storage** | No column created | No column created | Uses existing column | Uses existing column |
| **Query Usage** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes |
| **Instance Access** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Write Operations** | ❌ Read-only | ❌ Read-only (default) | ✅ Yes (with setter) | ✅ Yes |
| **Computation Level** | Database only | Both Python & SQL | Python only | Python only |

---

## 1. Column Properties

### 🎯 Purpose
Compute values at the **SQL/database level** using existing columns.

### ✅ When to Use
- Simple SQL computations
- Always want database-level calculation
- Performance-critical operations
- Automatic loading with entity

### 📝 Basic Syntax

```python
from sqlalchemy import Column, Integer, String, func
from sqlalchemy.orm import column_property

class User(Base):
    __tablename__ = 'users'
    
    id = Column(Integer, primary_key=True)
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    # Simple concatenation
    full_name = column_property(first_name + " " + last_name)
    
    # Using SQL functions
    name_length = column_property(func.length(first_name + last_name))
```

### 🔍 Advanced Examples

```python
class Order(Base):
    __tablename__ = 'orders'
    
    id = Column(Integer, primary_key=True)
    quantity = Column(Integer)
    unit_price = Column(Numeric(10, 2))
    tax_rate = Column(Numeric(5, 4))
    
    # Calculate total with tax
    total_amount = column_property(
        quantity * unit_price * (1 + tax_rate)
    )
    
    # Using CASE statements
    order_status = column_property(
        func.case(
            (quantity > 100, 'bulk'),
            (quantity > 10, 'standard'),
            else_='small'
        )
    )
```

### ⚠️ Limitations
- No Python-specific logic
- Limited to SQL operations
- Always computed by database
- Cannot be used for data transformation before storage

---

## 2. Hybrid Properties

### 🎯 Purpose
Provide **dual behavior**: Python implementation for instances, SQL implementation for queries.

### ✅ When to Use
- Need both instance access and query filtering
- Complex computations that differ between Python and SQL
- Want to use the same attribute in both contexts

### 📝 Basic Syntax

```python
from sqlalchemy.ext.hybrid import hybrid_property
from sqlalchemy import func

class User(Base):
    __tablename__ = 'users'
    
    first_name = Column(String(50))
    last_name = Column(String(50))
    email = Column(String(100))
    
    @hybrid_property
    def full_name(self):
        """Python implementation for instances"""
        return f"{self.first_name} {self.last_name}"
    
    @full_name.expression
    def full_name(cls):
        """SQL implementation for queries"""
        return func.concat(cls.first_name, ' ', cls.last_name)
```

### 🔍 Advanced Examples

```python
class Product(Base):
    __tablename__ = 'products'
    
    name = Column(String(100))
    price = Column(Numeric(10, 2))
    created_at = Column(DateTime, default=func.now())
    
    @hybrid_property
    def price_tier(self):
        """Python implementation"""
        if self.price < 10:
            return 'budget'
        elif self.price < 50:
            return 'standard'
        else:
            return 'premium'
    
    @price_tier.expression
    def price_tier(cls):
        """SQL implementation"""
        return func.case(
            (cls.price < 10, 'budget'),
            (cls.price < 50, 'standard'),
            else_='premium'
        )
    
    @hybrid_property
    def days_since_created(self):
        """Python implementation"""
        from datetime import datetime
        return (datetime.now() - self.created_at).days
    
    @days_since_created.expression
    def days_since_created(cls):
        """SQL implementation"""
        return func.date_part('day', func.now() - cls.created_at)
```

### 🔧 Hybrid Property with Setter

```python
class User(Base):
    __tablename__ = 'users'
    
    _password_hash = Column('password_hash', String(128))
    
    @hybrid_property
    def password_hash(self):
        return self._password_hash
    
    @password_hash.setter
    def password_hash(self, password):
        import hashlib
        self._password_hash = hashlib.sha256(password.encode()).hexdigest()
```

### 📊 Usage Examples

```python
# Instance access (uses Python implementation)
user = session.query(User).first()
print(user.full_name)  # "John Doe"

# Query usage (uses SQL expression)
users = session.query(User).filter(
    User.full_name.like('%John%')
).all()

# Ordering (uses SQL expression)
users = session.query(User).order_by(User.full_name).all()

# Grouping (uses SQL expression)
price_tiers = session.query(
    Product.price_tier,
    func.count(Product.id)
).group_by(Product.price_tier).all()
```

### ⚠️ Important Notes
- **Read-only by default** (unless you add a setter)
- **Two implementations required** for full functionality
- **No database column created**
- **Computed each time accessed** (not cached)

---

## 3. Data Manipulation Before Storage

### 🎯 Purpose
Transform/normalize data **before** it gets stored in the database.

### ❌ What Hybrid Properties DON'T Do
Hybrid properties **cannot** be used for data manipulation before storage:

```python
# ❌ This won't work for data transformation
@hybrid_property
def email(self):
    return self._email

@email.setter
def email(self, value):
    # This works, but it's not the typical use case for hybrid properties
    self._email = value.lower().strip()
```

### ✅ Proper Methods for Data Transformation

#### Method 1: Python Properties

```python
class User(Base):
    __tablename__ = 'users'
    
    _email = Column('email', String(100))
    _phone = Column('phone', String(20))
    
    @property
    def email(self):
        return self._email
    
    @email.setter
    def email(self, value):
        """Normalize email before storage"""
        self._email = value.lower().strip() if value else None
    
    @property
    def phone(self):
        return self._phone
    
    @phone.setter
    def phone(self, value):
        """Remove non-digits from phone"""
        if value:
            self._phone = ''.join(filter(str.isdigit, value))
        else:
            self._phone = None
```

#### Method 2: SQLAlchemy Events (Recommended)

```python
from sqlalchemy import event

class User(Base):
    __tablename__ = 'users'
    
    email = Column(String(100))
    phone = Column(String(20))
    name = Column(String(100))

# Event listeners for automatic data transformation
@event.listens_for(User.email, 'set')
def normalize_email(target, value, oldvalue, initiator):
    """Automatically normalize email on assignment"""
    return value.lower().strip() if value else None

@event.listens_for(User.phone, 'set')
def normalize_phone(target, value, oldvalue, initiator):
    """Remove all non-digits from phone"""
    return ''.join(filter(str.isdigit, value)) if value else None

@event.listens_for(User.name, 'set')
def title_case_name(target, value, oldvalue, initiator):
    """Convert name to title case"""
    return value.title().strip() if value else None
```

#### Method 3: Custom `__setattr__`

```python
class User(Base):
    __tablename__ = 'users'
    
    email = Column(String(100))
    
    def __setattr__(self, key, value):
        """Override setattr for custom transformations"""
        if key == 'email' and value:
            value = value.lower().strip()
        elif key == 'phone' and value:
            value = ''.join(filter(str.isdigit, value))
        
        super().__setattr__(key, value)
```

#### Method 4: Validators & Custom Types

```python
from sqlalchemy_utils import EmailType, PhoneNumberType
from sqlalchemy_utils.types.phone_number import PhoneNumber

class User(Base):
    __tablename__ = 'users'
    
    # EmailType automatically normalizes
    email = EmailType
    
    # PhoneNumberType handles phone formatting
    phone = PhoneNumberType(region='US')

# Custom validator
from sqlalchemy.orm import validates

class User(Base):
    __tablename__ = 'users'
    
    email = Column(String(100))
    
    @validates('email')
    def validate_email(self, key, address):
        """Validate and normalize email"""
        if address:
            address = address.lower().strip()
            if '@' not in address:
                raise ValueError('Invalid email address')
        return address
```

---

## 4. Computed Columns (Database-Level)

### 🎯 Purpose
Store computed values **in the database** itself.

### 📝 Syntax

```python
from sqlalchemy import Computed

class Order(Base):
    __tablename__ = 'orders'
    
    quantity = Column(Integer)
    unit_price = Column(Numeric(10, 2))
    tax_rate = Column(Numeric(5, 4), default=0.08)
    
    # Database-computed column (stored in DB)
    total_amount = Column(
        Numeric(10, 2),
        Computed('quantity * unit_price * (1 + tax_rate)')
    )
    
    # Virtual computed column (not stored, computed on-demand)
    discounted_price = Column(
        Numeric(10, 2),
        Computed('unit_price * 0.9', persisted=False)
    )
```

---

## 5. Common Patterns & Best Practices

### 🎨 Pattern: Complex Calculations

```python
class Employee(Base):
    __tablename__ = 'employees'
    
    base_salary = Column(Numeric(10, 2))
    bonus_percentage = Column(Numeric(5, 2))
    start_date = Column(Date)
    
    @hybrid_property
    def annual_compensation(self):
        """Python: Complex calculation with business logic"""
        if not self.base_salary:
            return 0
        
        bonus = self.base_salary * (self.bonus_percentage / 100)
        return self.base_salary + bonus
    
    @annual_compensation.expression
    def annual_compensation(cls):
        """SQL: Equivalent database calculation"""
        return cls.base_salary + (
            cls.base_salary * cls.bonus_percentage / 100
        )
    
    @hybrid_property
    def tenure_years(self):
        """Python: Date calculations"""
        if not self.start_date:
            return 0
        from datetime import date
        return (date.today() - self.start_date).days // 365
    
    @tenure_years.expression
    def tenure_years(cls):
        """SQL: Date calculations"""
        return func.extract(
            'year', 
            func.age(func.current_date(), cls.start_date)
        )
```

### 🎨 Pattern: Status Derivation

```python
class Task(Base):
    __tablename__ = 'tasks'
    
    due_date = Column(Date)
    completed_at = Column(DateTime)
    priority = Column(String(20))
    
    @hybrid_property
    def status(self):
        """Python: Complex status logic"""
        if self.completed_at:
            return 'completed'
        
        from datetime import date
        if self.due_date and self.due_date < date.today():
            return 'overdue'
        
        if self.priority == 'high':
            return 'urgent'
        
        return 'pending'
    
    @status.expression
    def status(cls):
        """SQL: Status derivation"""
        return func.case(
            (cls.completed_at.isnot(None), 'completed'),
            (cls.due_date < func.current_date(), 'overdue'),
            (cls.priority == 'high', 'urgent'),
            else_='pending'
        )
```

### 🎨 Pattern: Data Validation & Transformation

```python
from sqlalchemy import event
from sqlalchemy.orm import validates

class Customer(Base):
    __tablename__ = 'customers'
    
    email = Column(String(255))
    phone = Column(String(20))
    postal_code = Column(String(10))

# Comprehensive data transformation
@event.listens_for(Customer.email, 'set')
def normalize_email(target, value, oldvalue, initiator):
    if value:
        return value.lower().strip()
    return value

@event.listens_for(Customer.phone, 'set')
def format_phone(target, value, oldvalue, initiator):
    if value:
        # Remove all non-digits, then format
        digits = ''.join(filter(str.isdigit, value))
        if len(digits) == 10:
            return f"({digits[:3]}) {digits[3:6]}-{digits[6:]}"
        return digits
    return value

@validates('postal_code')
def validate_postal_code(self, key, postal_code):
    if postal_code:
        postal_code = postal_code.upper().strip()
        # Add your postal code validation logic here
    return postal_code
```

---

## 6. Performance Considerations

### ⚡ Optimization Tips

```python
class User(Base):
    __tablename__ = 'users'
    
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    # ✅ Good: Simple column property for basic concatenation
    full_name_simple = column_property(first_name + " " + last_name)
    
    # ⚠️ Consider: Hybrid property for complex logic
    @hybrid_property
    def full_name_formatted(self):
        # Python: Complex formatting
        if self.first_name and self.last_name:
            return f"{self.first_name.title()} {self.last_name.upper()}"
        return self.first_name or self.last_name or "Unknown"
    
    @full_name_formatted.expression
    def full_name_formatted(cls):
        # SQL: Simplified for database
        return func.concat(
            func.initcap(cls.first_name), 
            ' ', 
            func.upper(cls.last_name)
        )
```

### 📊 Query Performance

```python
# ✅ Good: Use hybrid properties in filters
users = session.query(User).filter(
    User.full_name.like('%John%')  # Uses SQL expression
).all()

# ✅ Good: Use for ordering
users = session.query(User).order_by(User.full_name).all()

# ⚠️ Be careful: Complex hybrid properties in queries
# Make sure SQL expression is optimized
```

---

## 7. Common Gotchas & Troubleshooting

### ❌ Common Mistakes

```python
# ❌ Wrong: Trying to store hybrid property values
class User(Base):
    full_name = Column(String(100))  # Don't do this
    
    @hybrid_property
    def full_name(self):  # This will conflict!
        return f"{self.first_name} {self.last_name}"

# ❌ Wrong: Forgetting SQL expression
class User(Base):
    @hybrid_property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"
    
    # Missing @full_name.expression - queries will fail!

# ❌ Wrong: Using Python-only operations in SQL expression
@full_name.expression
def full_name(cls):
    return cls.first_name.split()[0]  # .split() doesn't exist in SQL!
```

### ✅ Solutions

```python
# ✅ Correct: Different attribute names
class User(Base):
    # Stored columns
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    # Computed property (different name)
    @hybrid_property
    def display_name(self):
        return f"{self.first_name} {self.last_name}"
    
    @display_name.expression
    def display_name(cls):
        return func.concat(cls.first_name, ' ', cls.last_name)

# ✅ Correct: Handling None values
@hybrid_property
def safe_full_name(self):
    first = self.first_name or ""
    last = self.last_name or ""
    return f"{first} {last}".strip()

@safe_full_name.expression
def safe_full_name(cls):
    return func.trim(
        func.concat(
            func.coalesce(cls.first_name, ''),
            ' ',
            func.coalesce(cls.last_name, '')
        )
    )
```

---

## 8. Testing Examples

### 🧪 Unit Tests

```python
import pytest
from datetime import date, datetime

def test_hybrid_property_instance_access():
    user = User(first_name="John", last_name="Doe")
    assert user.full_name == "John Doe"

def test_hybrid_property_query():
    # Test SQL expression works in queries
    users = session.query(User).filter(
        User.full_name.like('%John%')
    ).all()
    assert len(users) > 0

def test_data_transformation():
    user = User(email="  JOHN@EXAMPLE.COM  ")
    session.add(user)
    session.commit()
    
    # Email should be normalized
    assert user.email == "john@example.com"

def test_column_property():
    order = Order(quantity=5, unit_price=10.00, tax_rate=0.08)
    session.add(order)
    session.commit()
    
    # Column property calculated by database
    assert order.total_amount == 54.00  # 5 * 10 * 1.08
```

---

## 9. Quick Decision Guide

### 🤔 Which Property Type Should I Use?

```
Do you need to store computed values?
├─ YES → Use Computed columns or regular columns with calculation logic
└─ NO → Continue...

Do you need to use this attribute in database queries (filtering, ordering)?
├─ YES → Continue...
│   └─ Is it a simple SQL operation?
│       ├─ YES → Use Column Property
│       └─ NO → Use Hybrid Property
└─ NO → Continue...

Do you need to transform data before storing?
├─ YES → Use SQLAlchemy Events or Python Properties
└─ NO → Use regular Python methods or properties
```

### 📋 Summary Checklist

- **Column Property**: Simple SQL computations, always database-level
- **Hybrid Property**: Dual Python/SQL behavior, complex computations
- **Python Property**: Data transformation, validation before storage
- **SQLAlchemy Events**: Automatic data transformation, most flexible
- **Computed Columns**: Store calculated values in database
- **Validators**: Data validation and transformation with error handling

---

## 10. Additional Resources

- [SQLAlchemy Hybrid Attributes Documentation](https://docs.sqlalchemy.org/en/14/orm/extensions/hybrid.html)
- [SQLAlchemy Column Properties Documentation](https://docs.sqlalchemy.org/en/14/orm/mapped_attributes.html#column-property)
- [SQLAlchemy Events Documentation](https://docs.sqlalchemy.org/en/14/orm/events.html)
- [SQLAlchemy Computed Columns](https://docs.sqlalchemy.org/en/14/core/defaults.html#computed-columns)

---

*This cheat sheet covers SQLAlchemy 1.4+ syntax. Some examples may need adjustment for SQLAlchemy 2.0+.*



