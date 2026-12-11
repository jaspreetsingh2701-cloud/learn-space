# LearnSpace Roadmap

The goal is depth of understanding, not speed. A milestone is complete when its implementation works, relevant tests pass, and the engineering decisions can be explained.

## Milestones

| Milestone | Focus | Main outcome |
|---|---|---|
| M0 | Engineering foundation | JavaScript, TypeScript, HTML/CSS and React fundamentals |
| M1 | Next.js fundamentals | App Router, routing, layouts, Server/Client Components and route boundaries |
| M2 | Rendering & React internals | SSR/CSR/SSG/ISR, RSC, hydration, Suspense, streaming and reconciliation |
| M3 | Networking | DNS, TCP/TLS, HTTP, CORS, preflight, cookies, fetch, cancellation, race conditions, retries, timeouts, debouncing, throttling, rate limiting and pagination |
| M4 | Data & backend integration | Route Handlers, Server Actions, REST, PostgreSQL, Prisma, Zod, CRUD and cache revalidation |
| M5 | Authentication & authorisation | Sessions, secure cookies, password hashing, protected routes and role-based access |
| M6 | Security | XSS, sanitisation, CSRF, SQL injection, CSP, security headers, upload security and OWASP fundamentals |
| M7 | State & application architecture | Context, Zustand, server/client/URL state, custom hooks and optimistic updates |
| M8 | Accessibility | WCAG 2.2 AA, semantics, keyboard support, screen readers, ARIA, focus management and accessible forms/dialogs |
| M9 | Testing | Unit, integration, component, API-mocking, E2E and accessibility tests |
| M10 | Performance & SEO | Images/fonts, code splitting, caching, CDN, Core Web Vitals, metadata and bundle analysis |
| M11 | Production engineering | Environment configuration, Docker, CI/CD, deployment, logging, monitoring and final review |

## Working method

1. Discuss the concept and why it matters.
2. Build the feature or an isolated experiment.
3. Inspect browser DevTools, network traffic and server logs.
4. Compare the initial approach with safer or more scalable alternatives.
5. Add tests and verify acceptance criteria.
6. Update `PROGRESS.md`.

We may deliberately demonstrate a flawed implementation (such as unsafe HTML rendering or uncancelled search requests) to observe the failure mode. Security experiments stay local and isolated.

## Completion criteria

- Planned feature or experiment is implemented.
- Relevant checks and tests pass.
- Key trade-offs and failure modes can be explained.
- Progress is updated.
- Changes are reviewed through a GitHub PR with green CI where CI is configured.

## Initial product scope

Course catalogue and search; course details and curriculum; learner authentication; lessons; enrolment and progress; quizzes; learner dashboard; admin content management; notifications. Implement incrementally; avoid premature infrastructure and dependencies.
