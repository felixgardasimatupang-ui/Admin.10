# FRONTEND_ARCHITECTURE.md

## PURPOSE

Dokumen ini menjelaskan seluruh standar frontend yang wajib digunakan.

Dokumen ini menjadi acuan tunggal bagi:

- Frontend Developer
- UI Designer
- AI Agent Frontend

---

# FRONTEND STACK

Framework:
- Next.js 15

Language:
- TypeScript Strict Mode

Styling:
- Tailwind CSS

UI Library:
- ShadCN UI
- Radix UI

Data Fetching:
- TanStack Query

Forms:
- React Hook Form
- Zod

State Management:
- Zustand

Table:
- TanStack Table

Charts:
- Recharts

Date:
- date-fns

---

# PROJECT STRUCTURE

src/

app/

components/

features/

hooks/

services/

stores/

types/

lib/

styles/

---

# DESIGN PRINCIPLES

1. Clean
2. Minimal
3. Fast
4. Mobile Friendly
5. Accessible

---

# UI RULES

Do not use:

- Bootstrap
- AdminLTE
- Metronic
- Generic Dashboard Templates

Use:

- Custom Design System

---

# DESIGN SYSTEM

Typography

Heading XL
Heading L
Heading M
Body
Caption

Spacing

4
8
12
16
24
32
48
64

Radius

8
12
16

---

# STATE MANAGEMENT

Auth Store

Attendance Store

Finance Store

Evaluation Store

Notification Store

---

# API COMMUNICATION

TanStack Query

Retry:
3

Cache:
5 minutes

Optimistic Update:
Enabled

---

# ERROR HANDLING

Toast

Modal

Fallback Screen

---

# PERFORMANCE

Lighthouse Target

Performance > 95

Accessibility > 95

SEO > 90

Best Practices > 95