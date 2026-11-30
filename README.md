# Barqa Property | Architecture case study

By Mohannad Tamer Mohamed

**Problem.** Barqa's sales team needed one place to track leads from the website and ad campaigns, assign them to staff, and manage follow-ups, appointments, and reservations. Buyers needed a public catalog and a way to request a callback or reserve a property.

**Architecture.** The catalog and staff CRM are separate browser interfaces backed by the same Supabase PostgreSQL database. Cloudflare Pages Functions handle public form submissions and integrations with Meta Lead Ads and WhatsApp. Staff sign in with Supabase Auth. PostgreSQL row-level security limits which records staff can access, and database functions enforce workflow rules for sensitive updates.

**Architecture pattern.** A layered web application. Browser pages handle presentation, Cloudflare Pages Functions handle intake and integrations, and Supabase enforces data access and workflow rules.

```mermaid
flowchart TD
    Forms["Website inquiries"] --> Intake["Cloudflare Pages Functions"]
    Ads["Meta Lead Ads"] --> Intake
    Intake --> DB["Supabase PostgreSQL"]
    CRM["Staff CRM"] --> Auth["Supabase Auth"]
    CRM -->|"Role-scoped reads and workflow updates"| DB
    CRM -->|"WhatsApp follow-up"| Intake
```

| Where to look | Responsibility |
| --- | --- |
| Root HTML, CSS, and JavaScript | Public catalog, project pages, forms, and staff CRM |
| `functions/` | Intake and external integrations |
| `supabase/migrations/` | Database schema, access policies, and workflow functions |
| `supabase/tests/` and `tests/` | Database permissions and browser workflow checks |

**Implementation detail.** Bulk lead assignment saves the new owner and pipeline stage in one database transaction. The update also records the change in the lead timeline, so staff can see when a lead moved and who owned it before.

[Public Barqa website](https://barqaproperty.com)
