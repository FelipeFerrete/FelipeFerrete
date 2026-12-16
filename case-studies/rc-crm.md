# Case-management CRM for a visa & passport agency

**Client:** RC Assessoria em Vistos & Passaportes · **Role:** tech lead & automation consultant · **Status:** pilot; business impact not yet measured.

> Private repository with client data. This document has no code, data, screenshots or operating details.

## Problem
A visa and passport agency tracks each case (documents, deadlines, status) in spreadsheets.
The team is not technical, and the data is highly sensitive: CPF, passport numbers and travel history, all covered by LGPD.

## Constraints
- **Sensitive personal data** must be protected from the start. It cannot be bolted on later.
- **Non-technical users:** if the tool feels heavier than a spreadsheet, the team goes back to the spreadsheet.
- **Long-term goal:** a monthly SaaS for other agencies, so isolation between tenants has to exist from day one.

## Architecture and decisions
- **Multi-tenant on Supabase/Postgres, isolated with row-level security.** Isolation is enforced in the database, not only in the frontend or API, so a query bug cannot leak one agency's data to another.
- **CPF and passport numbers have no direct read permission.** They are only reachable through a database function that writes to the audit trail. Reading sensitive data is always a recorded event.
- **Audit trail** for changes to cases and access to personal data.
- **Spreadsheet import,** because the agency's history lives in spreadsheets and adoption depends on not retyping it.
- **Automated tests in CI on every change,** covering business rules, tenant isolation and import.
- **Development uses anonymized data.**

## Stack
React · TypeScript · Supabase · PostgreSQL (RLS, functions) · CI on every change

## Honest status
- In pilot with one agency. There are no adoption, time-saved or revenue numbers yet, and I won't claim any.
- Becoming a SaaS for other agencies is a goal, not a fact.
