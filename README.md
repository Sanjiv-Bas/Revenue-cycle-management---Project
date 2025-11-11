💊 Revenue Cycle Management (MySQL)
📘 Overview

End-to-end hospital database for managing patients, doctors, appointments, prescriptions, billing, and insurance — built in MySQL.

🧩 Tables

patients → Patient details

doctors → Doctor info & department

prescription → Medications per visit

billing → Payments & status

appointments → Links patients, doctors, bills, prescriptions

insurance → Insurance company & claim status

🔗 Relationships

patients ↔ doctors, billing, appointments, insurance

appointments connects to billing + prescription

insurance links with appointments & billing

🧮 Key Features

Fully normalized relational design

Tracks payment & insurance flow

Supports revenue and claim analysis

Realistic hospital workflow simulation

🧾 Developer Info

Developer: Sanjiv B
Role: MySQL Database Developer
DBMS: MySQL 8.0+
