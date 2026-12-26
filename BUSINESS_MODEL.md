# Business Model and Sustainability Plan

## Context
The platform is a shuttle tracking API and mobile client for Nigerian universities. Likely constraints: tight budgets, slow procurement, unreliable power and internet, students sensitive to data costs, and limited campus IT capacity. These are assumptions to confirm with transport units.

## Option 1: Open-Core
The core (live map, routes, arrival estimates) is open source. Universities pay a licence for SSO, audit logs, high-availability clustering and analytics.

- **Strengths:** free entry; data can stay on university servers.
- **Weaknesses:** needs campus IT staff; the free/paid split can upset contributors; paid features take extra engineering.

## Option 2: Managed SaaS and Support
All code is open source. The team charges to host, monitor, back up, train and support.

- **Strengths:** little campus IT work needed; recurring income; no features held back.
- **Weaknesses:** hosting costs and uptime duty; others can host the same code; some universities may require local control of data.

## Illustrative economics (assumed figures, per year)
| | Open-Core | Managed SaaS |
|---|---|---|
| Price per university | ₦1,000,000 | ₦1,500,000 |
| Direct cost per university | ₦250,000 | ₦600,000 |
| Contribution per university | ₦750,000 | ₦900,000 |
| Team fixed cost | ₦4,500,000 | ₦3,600,000 |
| Universities to break even | 6 | 4 |

Break-even = fixed cost ÷ contribution per university. These are planning assumptions, not market research.

## Comparison
| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| Ease for universities | Low | High |
| Engineering effort | High | Medium |
| Operating risk | Low | High |
| Community trust | Medium | High |

## Recommendation
Use **Managed SaaS with an AGPL-3.0 core**. Start with a free or discounted pilot at FUTMinna, measure reliability and use, then approach other universities. Offer self-hosting with paid support where data must stay on campus. Keep student access free.

## IP protection
- **Licence:** AGPL-3.0 requires anyone who modifies the software and offers it over a network to share their source with its users. It does not stop competitors from hosting it.
- **Copyright:** contributors keep their copyright (Nigeria's Copyright Act 2022 protects software as literary work). A CLA is needed before any dual licensing.
- **Trademark:** register the project name and logo so forks cannot pass as the official service.
- **Ownership:** agree in writing what rights the university, students and maintainers hold before launch.

## Community trust
- Never move existing open features behind a paywall.
- Publish the roadmap and major decisions.
- Let universities export their data and leave at any time.
- Follow the Nigeria Data Protection Act 2023: track shuttles rather than students, inform drivers, collect only what is needed, and delete old location data.

## Risks
| Risk | Response |
|---|---|
| Late payment | Annual contracts with part payment in advance |
| Poor connectivity | Cache routes; send small location updates |
| Maintainers graduate | Document well and train successors |
| Hosting costs rise with the exchange rate | Review prices yearly |
