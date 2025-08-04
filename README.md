# Tech Knowledge Cheatsheets

This repository is a curated collection of cheatsheets for various technical concepts, with a focus on providing clear, concise, and practical examples.

## Table of Contents

- [Databases](#databases)
  - [SQLAlchemy Core](sql/sqlalchemy_core_cheatsheet.md)
  - [SQLAlchemy Properties & Hybrid Properties](sql/sqlalchemy_properties_cheatsheet.md)
  - [SQLAlchemy Result Methods](sql/sqlalchemy_result_methods_cheatsheet.md)
  - [SQLAlchemy Hybrid Property Notes](sql/hyrbid_property_note.md)
- [General Programming](#general-programming)
  - [Timezone Handling](timezone.md)

---

## Databases

A collection of cheatsheets covering various aspects of database technologies.

### [SQLAlchemy Core](sql/sqlalchemy_core_cheatsheet.md)

A comprehensive guide to SQLAlchemy Core, covering everything from basic setup and connection to advanced topics like window functions, CTEs, and connection pooling. This is a great resource for anyone who wants to write raw SQL queries in a Pythonic way.

### [SQLAlchemy Properties & Hybrid Properties](sql/sqlalchemy_properties_cheatsheet.md)

This cheatsheet provides a detailed comparison of different property types in SQLAlchemy, including `column_property`, `hybrid_property`, and standard Python properties. It explains when to use each type and provides practical examples for computed attributes, data transformation, and more.

### [SQLAlchemy Result Methods](sql/sqlalchemy_result_methods_cheatsheet.md)

A guide to the various methods available on SQLAlchemy's `Result` object. It explains the differences between methods like `scalar_one()`, `one_or_none()`, `fetchall()`, and `first()`, helping you choose the right method for fetching data in different scenarios.

### [SQLAlchemy Hybrid Property Notes](sql/hyrbid_property_note.md)

A focused note on the correct implementation of hybrid properties in SQLAlchemy. It emphasizes the need for both a Python implementation and a SQL expression, and provides clear examples of how to set them up correctly.

---

## General Programming

Cheatsheets for general programming concepts.

### [Timezone Handling](timezone.md)

A cheatsheet for handling timezone-aware and timezone-naive `datetime` objects in Python. It covers the basics of creating and converting `datetime` objects, as well as best practices for working with timezones in SQLAlchemy.
