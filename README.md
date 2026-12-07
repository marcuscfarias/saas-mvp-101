# saas-mvp-101
A practical, step-by-step guide to building a SaaS MVP from idea to launch

## Macro Checklist

Each step has its own file with the micro steps. Move to the next step only when the exit criteria are met.

- [ ] **[0. Discovery](steps/00-discovery.md)**: Understand the problem before the solution.
  - Exit: recurring pain confirmed through customer interviews.
- [ ] **[1. Scope & Features](steps/01-scope-and-features.md)**: Define the smallest thing that solves the pain.
  - Exit: prioritized core features, pricing hypothesis, success metrics.
- [ ] **[2. Product Design](steps/02-product-design.md)**: Sitemap & user flows; design system starting from a prebuilt main layout.
  - Exit: core flows mapped, layout + base components ready.
- [ ] **[3. Architecture Decisions (what)](steps/03-architecture-decisions.md)**: Tenancy, code structure, identity, billing, usage events, product analytics, environments, observability, security baseline.
  - Exit: decisions recorded (ADRs).
- [ ] **[4. Frontend Stack & Pages](steps/04-frontend-stack-and-pages.md)**: Build the UI from the design.
  - Exit: all core pages navigable (mock data where needed).
- [ ] **[5. Landing Page & Waitlist](steps/05-landing-page-and-waitlist.md)**: Value proposition + real screenshots.
  - Exit: page live on simple static hosting, waitlist collecting leads.
- [ ] **[6. Infrastructure & Environments](steps/06-infrastructure-and-environments.md)**: Hosting, CI/CD, environments, backups.
  - Exit: app deployed to production through CI/CD.
- [ ] **[7. Product Foundations (how)](steps/07-product-foundations.md)**: Choose libraries/tools for each decision in step 3, then implement.
  - Exit: reusable starter template (auth, tenancy, billing, analytics, email, observability).
- [ ] **[8. Core Workflows (how)](steps/08-core-workflows.md)**: Choose libraries/approach for each workflow, then implement.
  - Exit: core workflows working end-to-end and tested.
- [ ] **[9. Launch](steps/09-launch.md)**: Legal, onboarding, support, go-to-market.
  - Exit: waitlist invited, first active/paying users.
- [ ] **[10. Iterate](steps/10-iterate.md)**: Measure, learn, decide.
  - Exit: metrics reviewed against step 1; backlog prioritized; decide to persevere, pivot, or stop.
