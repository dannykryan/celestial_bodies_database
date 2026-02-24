# Universe Database

A relational database project built with PostgreSQL demonstrating structured data modeling, hierarchical relationships, constraints, and foreign key enforcement.

The project models a fictional universe containing galaxies, stars, planets, moons, and constellations — implemented using proper relational database principles.

---

## 🧱 Project Overview

This database was designed to demonstrate:

- Table relationships using foreign keys
- Primary keys with auto-incrementing sequences
- Data integrity constraints (NOT NULL, UNIQUE, DEFAULT)
- Proper normalization
- Use of multiple SQL data types
- Database export and reproducibility

It includes a complete PostgreSQL database dump (`universe.sql`) for easy replication.

---

## 🗂 Database Structure

### Tables

- `galaxy`
- `star`
- `planet`
- `moon`
- `constellation`

### Relationships

The database follows a hierarchical structure:


galaxy
└── star
└── planet
└── moon


Each table enforces referential integrity using foreign keys.

---

## 🔑 Key Features

- 5 relational tables
- Foreign key constraints
- Primary keys with auto-increment
- UNIQUE constraints
- NOT NULL constraints
- Use of INT, NUMERIC, TEXT, BOOLEAN, and VARCHAR data types
- Seeded with sample data
- Fully exportable and reproducible via `universe.sql`

---

## 🚀 How to Run

### 1. Clone the repository
git clone https://github.com/your-username/universe-database.git
cd universe-database

### 2. Import the database
psql -U your_username -d postgres -f universe.sql

(or restore into a new database)

## 🛠 Technologies Used

- PostgreSQL
- SQL
- pg_dump for database export

## 📌 What I Learned

This project strengthened my understanding of:

- Database schema design
- Referential integrity
- Relational modeling
- Data constraints
- Database export & backup strategies
