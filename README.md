# Daniel Nawal

**Full-stack engineer — I build and run multi-tenant SaaS in production, not demos.**

I design, ship and operate a white-label GPS tracking platform used by **~56 distributors
across Latin America** with **2,600+ active devices**, plus the ~24 products built around
it. I own the whole path: database, backend, web, mobile apps, servers, billing and the
incident at 2am.

📍 Colombia · Working in Spanish, English and Portuguese (pt-BR)

---

## What I actually run

| | |
|---|---|
| **Billing SaaS** | Multi-tenant subscription portal on ERPNext/Frappe: checkout with PayPal and Wompi, per-service pricing, automatic suspension and reactivation, invoice-after-payment, revenue attribution back to the lead that produced it |
| **GPS platform** | White-label tracking for ~56 distributors, each with their own domain, branding and **strictly isolated data** |
| **Mobile** | React Native / Expo apps **published on Google Play and the App Store**, derived from one shared base and rebranded per distributor |
| **Sales automation** | Multi-tenant WhatsApp bot platform (Laravel + Baileys): 67 rules in 3 languages, LLM intent layer with **rule-based fallback so it keeps selling when the AI is down**, CRM sync, lead scoring |
| **Web** | Two multilingual sites generated from Python: **741 pages** (appogio.com) and 205 (starlinkgps.net), in Spanish, English and Portuguese, on Cloudflare Pages |
| **Infrastructure** | 6 servers under my own monitoring tool, Docker, MariaDB master–slave replication, Nginx, Cloudflare, automated backups |

**Stack:** PHP (Laravel) · Python (Frappe/ERPNext) · TypeScript / React Native · Vue ·
JavaScript · MariaDB · Redis · Docker · Nginx · Cloudflare

---

## How I work

**I verify before I claim.** Multi-tenant isolation gets tested with two real tenants
before it ships. A migration gets a dry run and a backup. "It should work" is not a
result — a measurement is.

**I report what I could not verify.** Every piece of work I hand over says explicitly what
was tested, how, and what was left untested and why. Silent failures are the expensive
kind, so I go looking for them: an AI engine that had been dead for weeks behind a working
fallback; an A/B test that recorded the message *before* choosing which variant to send,
so it had never measured anything; a WhatsApp button on 197 pages pointing at a
disconnected number.

**I write commit messages for the next person.** What changed, why, what was measured,
what was decided on purpose and what is still open.

**I favour the simplest thing that holds.** Code someone else has to maintain at 2am beats
clever code. When I add a dependency on something fragile — an external AI, a third-party
API — I make sure the system still does its job without it.

---

## Selected work

Most repositories are **private** because they hold production business logic for a
running company. Happy to walk through any of them, or grant read access, on request.

- **appogio-billing** — subscription billing and provisioning portal (Python / Frappe)
- **whatstar** — multi-tenant WhatsApp automation platform (PHP / Laravel + Node)
- **camfleet** — vehicle video surveillance, JT1078 streaming (Vue)
- **routeos** — multi-tenant route control SaaS (JavaScript)
- **appogio-gen** — static site generator: 741 pages, 3 languages, product catalogue
- **centinela** — server monitoring and alerting
- **app-cliente-gps** and white-label variants — React Native / Expo, shipped to both stores

---

## Contact

📧 clientesgpscontrol@gmail.com
