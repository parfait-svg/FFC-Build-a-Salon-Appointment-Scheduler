#  Salon Appointment Scheduler

This project is part of the FreeCodeCamp Relational Database Certification.

It is a Bash + PostgreSQL application that simulates a salon appointment booking system.

---

##  Project Description

The system allows users to:

- View available salon services
- Select a service
- Enter their phone number
- Register as a new customer (if not already in database)
- Book an appointment with a selected time

All data is stored in a relational PostgreSQL database.

---

##  Technologies Used

- PostgreSQL
- Bash scripting
- SQL
- Linux terminal

---

##  Database Structure

### Services Table
- service_id (PRIMARY KEY)
- name (VARCHAR)

### Customers Table
- customer_id (PRIMARY KEY)
- phone (UNIQUE)
- name

### Appointments Table
- appointment_id (PRIMARY KEY)
- customer_id (FOREIGN KEY)
- service_id (FOREIGN KEY)
- time

---
