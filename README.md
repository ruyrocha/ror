# RoR

Ru?y On Rails is a fork of Rails core with the top 30 most wanted features the
community wants.

## What?

These are the top 30 missing features, and most wanted by the community:

| Rank | Feature                                                 | Status (Dec 2026)                                                           |
| ---- | ------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1    | Authorization (policies, roles, permissions)            | Missing — #1 request; Rails 8 covers authentication only                    |
| 2    | Soft deletes / archival                                 | Missing — longest-running request (Paranoia, Discard)                       |
| 3    | Built-in full-text search                               | Shipping in 8.2 — Active Search (SQLite/Postgres/MySQL + Typesense/Elastic) |
| 4    | Pagination                                              | Missing — Pagy, Kaminari                                                    |
| 5    | Admin dashboard generator                               | Missing — core refuses (Avo, Administrate)                                  |
| 6    | First-class multi-tenancy                               | Gem exists (active_record_tenanted), upstreaming hoped                      |
| 7    | Form objects / input validation                         | Missing — DIY or gems                                                       |
| 8    | Service objects / business-logic conventions            | Missing — no official pattern                                               |
| 9    | Feature flags                                           | Missing — Flipper                                                           |
| 10   | Audit trail / record versioning                         | Missing — paper_trail, audited                                              |
| 11   | Billing / payments integration                          | Missing — pay-rails (Laravel has Cashier)                                   |
| 12   | First-class UI component system                         | Missing — ViewComponent is third-party                                      |
| 13   | Modern frontend path (starter kits, Vite, JS stability) | Missing — vite_rails community                                              |
| 14   | Job workflows / state machines                          | Partially shipping — continuations (8.1), workflows on 8.2 roadmap          |
| 15   | Domain events / transactional outbox                    | Partially covered by 8.1 structured events                                  |
| 16   | ORM completeness (UNION, window functions, views)       | Missing — raw SQL or gems                                                   |
| 17   | Static typing (official RBS/Sorbet signatures)          | Missing — community tools only                                              |
| 18   | Ractor safety / deep async I/O                          | Active work for 8.2                                                         |
| 19   | API versioning                                          | Missing — hand-rolled namespacing                                           |
| 20   | OpenAPI spec generation                                 | Missing                                                                     |
| 21   | Complete auth (OAuth, 2FA, magic links, JWT)            | Missing beyond the password generator                                       |
| 22   | AI-native support (pgvector, LLM SDK, AGENTS.md)        | Community-driven — ruby_llm; MCP tooling coming                             |
| 23   | Zero-downtime / online schema-change tooling            | Missing — strong_migrations discipline                                      |
| 24   | Error tracking & observability                          | Missing — solid_errors, Sentry                                              |
| 25   | Webhooks framework                                      | Missing — hand-built                                                        |
| 26   | Modularization (engines, domain packages)               | Missing — Hanami has slices                                                 |
| 27   | Test data story (factories vs fixtures)                 | Missing — FactoryBot                                                        |
| 28   | GraphQL support                                         | Missing — graphql-ruby                                                      |
| 29   | Money / currency types                                  | Missing — money-rails                                                       |
| 30   | Geospatial support (PostGIS)                            | Missing — separate adapter gem                                              |

---

## License

MIT. See [LICENSE](LICENSE).
