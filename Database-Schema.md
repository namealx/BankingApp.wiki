# Database Schema

Приложение использует локальную базу данных **SQLite** через библиотеку `SQLite.swift`. База данных создаётся при первом запуске приложения и хранится в директории Documents.

---

## Физическая ER-модель БД
![Physical ERD](https://raw.githubusercontent.com/namealx/BankingApp/main/assets/diagrams/physical_db_model.png)

---

## DDL Скрипты создания таблиц

```sql
-- Пользователи
CREATE TABLE IF NOT EXISTS users (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    login       TEXT UNIQUE NOT NULL,
    password    TEXT NOT NULL,
    full_name   TEXT NOT NULL,
    email       TEXT NOT NULL,
    phone       TEXT NOT NULL,
    created_at  REAL NOT NULL
);

-- Счета
CREATE TABLE IF NOT EXISTS accounts (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id     INTEGER NOT NULL,
    name        TEXT NOT NULL,
    type        TEXT NOT NULL,
    balance     REAL NOT NULL DEFAULT 0,
    currency    TEXT NOT NULL DEFAULT 'BYN',
    FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
);