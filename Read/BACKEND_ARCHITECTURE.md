# BACKEND_ARCHITECTURE.md

## PURPOSE

Dokumen ini menjelaskan seluruh arsitektur backend.

---

# STACK

Framework:
NestJS

Language:
TypeScript

ORM:
Prisma

Database:
PostgreSQL

Cache:
Redis

Queue:
BullMQ

Realtime:
Socket.IO

---

# ARCHITECTURE

Clean Architecture

Controller

Use Case

Service

Repository

Database

---

# MODULES

Auth

User

Student

Parent

Tutor

Class

Schedule

Attendance

Evaluation

Finance

Payroll

Notification

Audit

Analytics

---

# AUTHENTICATION

JWT

Refresh Token

RBAC

Permission Based Access

---

# EVENT DRIVEN

Payment Success

↓

Update Invoice

↓

Send Notification

↓

Update Dashboard

---

# CACHE STRATEGY

Dashboard

Session

Statistics

---

# QUEUE STRATEGY

WhatsApp Queue

Email Queue

Payroll Queue

Report Queue

---

# SECURITY

Argon2

Rate Limit

IP Tracking

Audit Log

CSRF Protection

Input Validation

---

# LOGGING

Application Log

System Log

Audit Log

Security Log