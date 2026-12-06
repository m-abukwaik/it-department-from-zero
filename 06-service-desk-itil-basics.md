# 06 · Service Desk and ITIL Basics

Turn "people calling IT for everything" into a simple, measurable service, using practical ITIL ideas without heavy bureaucracy.

## Goal
- One way to contact IT
- Every request tracked, prioritized and closed
- Clear response times
- Repeatable processes for common requests
- Data for reports and improvement

---

## Step 1: One front door
| Channel | Use |
|---|---|
| **Ticketing tool / form** (main) | All requests and issues |
| Shared IT email (`it@<your-domain>`) | Converts to tickets automatically |
| Phone / chat | **Urgent only**, then logged as a ticket |

> Tools: Microsoft Forms + Lists + Power Automate (low cost), or a helpdesk tool (Freshservice, Jira Service Management, etc.).

## Step 2: Ticket types (ITIL basics)
| Type | Meaning | Example |
|---|---|---|
| **Incident** | Something is broken | "Outlook isn't working" |
| **Service request** | Asking for something standard | "New laptop", "Access to a folder" |
| **Problem** | Root cause of repeated incidents | "Wi-Fi drops every afternoon" |
| **Change** | Planned change to IT systems | "Firewall firmware upgrade" |

## Step 3: Priorities and targets (SLA)
| Priority | Example | Response | Resolve target |
|---|---|---|---|
| P1: Critical | Site / internet down, many users affected | 15 min | 4 h |
| P2: High | One key user or system down | 1 h | 8 h |
| P3: Normal | Single-user issue, workaround exists | 4 h | 2 days |
| P4: Low | Requests, questions | 1 day | 5 days |

Share these with management and users. It sets expectations.

## Step 4: Standard processes
| Process | Steps |
|---|---|
| **New joiner** | HR form → account + license → device → access → welcome guide |
| **Leaver** | HR notice → block account → collect device → transfer data |
| **Access request** | Request → manager approval → grant → log |
| **Change** | Plan → approval → maintenance window → test → rollback plan → close |
| **Major incident** | Fix first → update users regularly → root cause → report |

> Automate approvals where possible (e.g. manager → department head → HR), then nothing is lost in email.

## Step 5: Knowledge base
- Short how-to articles for repeated questions (VPN, printer, MFA, Wi-Fi)
- Users fix simple things themselves, and tickets go down

## Step 6: Measure
| KPI | Target (example) |
|---|---|
| Tickets per month | Trend ↓ over time |
| % resolved within SLA | ≥ 90% |
| First-contact resolution | ≥ 60% |
| User satisfaction | ≥ 4 / 5 |
| Top 5 issue categories | Used to find problems |

---

## Deliverables
- [ ] Ticketing tool / form live
- [ ] Ticket types + priorities defined
- [ ] SLA shared with the business
- [ ] Joiner / leaver / access / change processes documented
- [ ] Knowledge base started (top 10 articles)
- [ ] Monthly KPI report

## Lessons from the field
- **Log even quick fixes.** They show workload and justify the team / budget.
- **Repeated incidents = a problem.** Fix the cause, not the symptom.
- **Simple beats perfect.** Start with a form and a list, and improve later.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
