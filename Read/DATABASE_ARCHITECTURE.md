# DATABASE_ARCHITECTURE.md

## PURPOSE

Dokumen ini menjelaskan seluruh standar database.

---

# DATABASE

PostgreSQL

Version:
16+

---

# PRIMARY KEY

UUID v7

---

# REQUIRED COLUMNS

id

created_at

updated_at

deleted_at

---

# INDEX STRATEGY

email

phone

student_code

invoice_number

attendance_date

---

# TABLE GROUPS

AUTH

users

roles

permissions

---

ACADEMIC

students

parents

tutors

classes

subjects

programs

---

ATTENDANCE

attendance_students

attendance_tutors

attendance_qr_tokens

---

FINANCE

invoices

payments

transactions

---

PAYROLL

payrolls

payroll_items

---

NOTIFICATION

notifications

templates

---

AUDIT

audit_logs

---

# BACKUP

Daily

Weekly

Monthly

---

# RETENTION

Audit Logs:
5 Years

Attendance:
10 Years

Finance:
10 Years