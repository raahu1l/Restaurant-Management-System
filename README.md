 <div align="center">

# 🍽️ Saffron & Slate

**Restaurant Management System — Full-stack DBMS academic project**

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-Frontend-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-REST_API-black?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

</div>

---

## 📖 Description

Saffron & Slate is a full-stack restaurant management system designed to manage restaurant operations through a React interface, Express REST API, and MySQL relational database.

## ❗ Problem

Managing restaurant operations involves handling customers, menu items, tables, orders, billing, staff, and payments. This project brings these operations together in a centralized system backed by a structured relational database.

## 📱 Features

- **Customer Management:** Create, view, update, and delete customer records.
- **Menu Management:** Manage menu items and their details.
- **Table Management:** Maintain restaurant table records.
- **Staff Management:** Manage staff information.
- **Order Management:** Track orders and individual order items.
- **Billing & Payments:** Maintain bills, payment records, and outstanding balances.
- **Dashboard & Reports:** View sales, top-selling items, staff performance, payment methods, and outstanding bills.
- **Database Integrity:** Relational constraints, foreign keys, and parameterized SQL queries.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Node.js, Express |
| Database | MySQL 8.0.16+ |
| API | REST API |
| Database Tools | MySQL Workbench |

## 🗄️ Database Design

The database consists of **8 relational tables and 93 sample records**.

- Customers
- Menu Items
- Restaurant Tables
- Staff
- Orders
- Order Items
- Bills
- Payments

Includes primary keys, foreign keys, `NOT NULL`, `UNIQUE`, `CHECK`, and `DEFAULT` constraints, along with three reporting views.

## 🧠 SQL Concepts Demonstrated

The project includes 14 demonstration queries covering:

- SELECT, WHERE, ORDER BY
- INNER JOIN and relational queries
- Nested and aggregate queries
- GROUP BY and HAVING
- Multi-criteria filtering
- Top-selling product analysis

## 🏗️ Project Structure

```text
Saffron-and-Slate/
├── frontend/                 # React + Vite application
├── backend/
│   ├── sql/
│   │   ├── schema.sql        # Database and table definitions
│   │   ├── seed.sql          # Sample database records
│   │   ├── views.sql         # Reporting views
│   │   └── queries.sql       # SQL demonstration queries
│   └── ...
└── docs/                     # ER diagram, architecture,
                              # report notes and test cases
```
## 📄 License

MIT

---

## 👨‍💻 Author

**Rahul Walawalkar**

GitHub: [@raahu1l](https://github.com/raahu1l)

Built as an academic DBMS project to explore full-stack development, relational database design, SQL concepts, and REST API integration.

Thanks for stopping by! I hope you enjoy exploring this project as much as I enjoyed building it.

⭐ If you like this project or find it useful, consider giving it a star!
