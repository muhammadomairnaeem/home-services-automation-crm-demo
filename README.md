# Home Services Automation CRM

**A tested, configurable CRM and n8n automation demonstration for appointment-based service businesses.**

This portfolio case study models the journey from a customer enquiry to an approved quote, a scheduled job and an invoice. The goal is to give office staff a single place to manage work, reduce repeated administration, and see when an automation needs human attention.

> Demo only. The companies, customers, appointments and financial figures shown are fictional. Live messaging, external calendar, payments and paid AI providers are disabled. Implementation source, workflows, credentials and data remain private.

![CRM overview: fictional roofing company, job schedule, leads and exceptions](overview.png)

## What the system demonstrates

| Capability | Business purpose |
| --- | --- |
| Enquiry capture, deduplication and qualification | Track requests and assign them to staff |
| Shared inbox, FAQ and human handoff | Keep customer conversations organized |
| Appointment scheduling and no-show reminders | Check availability, avoid conflicts and follow up on eligible bookings |
| Quote review, job dispatch and invoicing | Progress a job from enquiry through an approval-controlled workflow |
| Automation centre and audit history | Preview and run approved recipes, see outcomes, identify failures |
| Reporting, role-based access and separate organization data | Let staff see relevant operational information |

![Automation centre: predefined recipes with preview and run controls](automations.png)

## Example workflow

A customer asks for a roof inspection. The system records and qualifies the enquiry, assigns the appropriate employee, checks the available slot, commits a booking, checks reminder eligibility and records every stage in the CRM timeline. Staff can approve a quote or take over instead of relying on unreviewed AI actions.

![Successful native staging n8n execution 206 with correlated CRM timeline](journey.png)

![Synthetic invoice ledger and document review queue](invoices.png)

## Technical architecture

- Responsive browser CRM and TypeScript/Node.js application service.
- n8n orchestration with 16 recipe definitions plus shared validation, scheduled processing and dedicated error handling; optional recipes are gated by configuration.
- Separate PostgreSQL databases for the CRM and n8n in an isolated Docker Compose deployment. A separate native staging profile was also tested.
- Transactional booking rules, request deduplication, role checks, durable queue, bounded retries, quarantine and correlated incident review.
- Local Ollama/Qwen advisory classification checked in native staging; deterministic simulation in the container profile. External provider adapters are not live integrations.

## Runtime verification — December 30, 2026

The following checks ran against the isolated Docker/PostgreSQL instance, not just the native prototype.

| Check | Observed result |
| --- | --- |
| Docker services and published n8n definitions | Four services running, 19 active definitions |
| Booking journey | Webhook execution #1 succeeded; one synthetic lead and visit |
| Duplicate replay | No additional lead or visit |
| Occupied slot | Webhook #3 rejected; Error Trigger execution #5 succeeded and one correlated alert was recorded |
| Concurrent booking | 12 competing requests, exactly one booking; 11 safely rejected for review |
| Access checks | Unauthenticated and cross-organization attempts rejected |
| Service restart | CRM run records and n8n execution history persisted |

The separate native staging test report also recorded 31 core, 13 offline and 30 provider/access checks passing. The screenshots above are actual native staging captures with synthetic data; the PostgreSQL results are from the independently executed container trial. These are scoped functional tests, not a real-client performance or security certification.

## Intended use and deployment status

Designed as a customizable starting point for roofing, HVAC, electrical, plumbing and cleaning workflows. Each real deployment would need an agreed business process, official provider integration tests, production identity, HTTPS, backups and recovery, security/privacy review, cost limits, appropriate licensing and customer acceptance testing. The current demo does not claim measured client savings, real payments or a live production service.

**Portfolio:** Muhammad Omair Naeem. Contact through the [GitHub profile](https://github.com/muhammadomairnaeem) for a guided demonstration or a scoped implementation discussion. This public repository contains documentation and screenshots only.