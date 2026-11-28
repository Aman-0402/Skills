# Website and app checklist

Use this when planning, building and before shipping a website, app or API.

- **Core** items apply to almost any project that has users or a server. Check each one.
- **When needed** items depend on scale or features. Decide yes or no, and do not add them without a reason.

## Security: input and requests

Core:

- [ ] Input validation: reject bad input at every entry point
- [ ] Data validation on the server: never trust browser checks
- [ ] SQL injection: parameterized queries or an ORM
- [ ] XSS (cross-site scripting): escape output, avoid raw HTML
- [ ] CSRF: tokens or SameSite cookies on state-changing requests
- [ ] Rate limiting: limit requests per user and IP
- [ ] HTTPS / TLS: everywhere, redirect HTTP
- [ ] Security headers: HSTS, nosniff and related
- [ ] Content Security Policy: restrict which scripts and sources load
- [ ] Dependency vulnerabilities: audit packages regularly
- [ ] IDOR: check the user owns each record they request by ID
- [ ] Mass assignment: allow only listed fields in updates

When needed:

- [ ] File upload security: check type and size, rename, store safely
- [ ] SSRF: restrict server-side requests to user-supplied URLs
- [ ] Open redirects: allow only known redirect targets
- [ ] Path traversal: never build file paths from raw input
- [ ] Command injection: never pass raw input to a shell
- [ ] Clickjacking: block unwanted framing
- [ ] Penetration testing: authorized targets only

## Accounts and access

Core:

- [ ] Authentication: who is the user
- [ ] Authorization: what may the user do, checked on the server
- [ ] Session management: expiry, logout, regenerate on login
- [ ] Cookie flags: HttpOnly, Secure, SameSite
- [ ] Hashing vs encryption: hash passwords, never encrypt them
- [ ] Salting: use a password hash that salts each password
- [ ] Brute force protection: slow down repeated attempts
- [ ] Password reset flows: single-use, expiring links
- [ ] Principle of least privilege: give the minimum access needed

When needed:

- [ ] Account lockout: avoid letting attackers lock out real users
- [ ] Two-factor authentication
- [ ] Magic links
- [ ] Passkeys
- [ ] Single sign-on (SSO)
- [ ] Role-based access control
- [ ] Row-level security
- [ ] API keys: scoped and revocable
- [ ] Token expiration and refresh

## Secrets and data protection

Core:

- [ ] Environment variables: configuration outside the code
- [ ] Secrets management: never commit secrets or send them to the browser
- [ ] Encryption in transit
- [ ] Data privacy (GDPR): collect little, allow deletion

When needed:

- [ ] Secret rotation
- [ ] Encryption at rest
- [ ] Audit logs: who changed what and when

## Database

Core:

- [ ] Database indexing: index columns used to filter, join and sort
- [ ] Database migrations: versioned, tested, reversible where possible
- [ ] Database normalization: store each fact once
- [ ] Backups: automatic, and test a restore
- [ ] Connection pooling

When needed:

- [ ] Soft deletes
- [ ] Race conditions: transactions, locks or unique constraints
- [ ] Read replicas
- [ ] Disaster recovery: written recovery steps

## API and reliability

Core:

- [ ] HTTP status codes: use the right one
- [ ] Error handling: handle failures, hide internals from users
- [ ] Timeouts: on every external call
- [ ] API documentation

When needed:

- [ ] Exponential backoff: wait longer between retries
- [ ] Idempotency: a repeated request must not act twice
- [ ] Circuit breakers: stop calling a failing service
- [ ] Webhooks: verify signatures, handle repeats
- [ ] API versioning
- [ ] Health checks
- [ ] Graceful shutdown: finish current work before exit

## Speed and scale

Core:

- [ ] Caching
- [ ] Performance budgets: set size and load-time limits

When needed:

- [ ] Cache invalidation
- [ ] CDNs
- [ ] Load balancing
- [ ] Reverse proxies
- [ ] API gateways
- [ ] Horizontal vs vertical scaling
- [ ] Stateless services
- [ ] Message queues
- [ ] Background jobs
- [ ] Cron jobs
- [ ] Load testing
- [ ] Profiling: measure before optimizing

## Code quality and bugs

Core:

- [ ] Automated testing
- [ ] Unit vs integration vs end-to-end tests: pick the right level
- [ ] Code review
- [ ] Debugging: find the cause before fixing
- [ ] Reading error messages
- [ ] Reading documentation: match the library version in use
- [ ] Async / await: await promises and handle rejections
- [ ] Time zones: store UTC, show local
- [ ] Character encoding: UTF-8 throughout

When needed:

- [ ] Concurrency
- [ ] Memory leaks
- [ ] Technical debt: note shortcuts and revisit them

## Deployment and teamwork

Core:

- [ ] CI/CD: run checks automatically before deploy
- [ ] Branching strategies
- [ ] Staging environments: test before production

When needed:

- [ ] Docker
- [ ] Infrastructure as code
- [ ] Feature flags
- [ ] Semantic versioning

## Watching production

Core:

- [ ] Logging: never log passwords, tokens or personal data
- [ ] Error tracking
- [ ] Uptime monitoring
- [ ] Cost monitoring: set spending alerts

When needed:

- [ ] Monitoring: metrics for load, latency and errors
- [ ] Alerting
- [ ] Structured logging
- [ ] Distributed tracing

## Legal and privacy before launch

Check these four even before the first sale. Laws differ by country and by who your users are, so confirm what applies, with legal advice when it matters. This is not legal advice.

Core:

- [ ] Age check at sign-up: decide the minimum age, ask in a neutral way, and block or get verified parental consent for younger users. The age limit varies (for example COPPA in the US covers under 13, GDPR consent defaults to 16, and India's DPDP Act treats under 18 as a child)
- [ ] Google Fonts: self-host the font files so visitors' IP addresses are not sent to Google (a German court ruled against remote loading without consent)

When needed:

- [ ] Session replay in analytics: if used, get consent before recording where required, mask form fields and personal data, and say so in the privacy policy
- [ ] Unsubscribe link in emails: in every marketing email, working without a login, and honored promptly

## User experience

Core:

- [ ] Accessibility
- [ ] Mobile responsiveness

Also see [SEO, AEO and GEO rules](references/feedback-seo-aeo-geo.md) and [design guidelines](references/feedback-web-design-guidelines.md).
