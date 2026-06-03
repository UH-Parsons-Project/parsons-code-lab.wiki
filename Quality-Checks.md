## Security Check
> **Checked at release:** `0.1.24`  

The security audit was performed mainly by an AI assistant (Claude Opus 4.8, Anthropic) which was given full read access to the project codebase and conducted a comprehensive review. This included static analysis of the source code, inspection of API endpoint definitions, authentication and authorization logic, environment variable handling, and database query patterns.

[View Changes](https://github.com/UH-Parsons-Project/parsons-code-lab/pull/451)

Areas covered in the review:

- **CORS** — no longer wildcard; explicit origins per environment via `ALLOWED_ORIGINS` env var
- **Student session hijacking** — cookie now holds a `secrets.token_urlsafe(32)` opaque token, not the raw DB integer ID; logout invalidates the token in the database
- **Insecure cookies** — both teacher and student session cookies respect `COOKIE_SECURE=true` in production/staging manifests
- **Database queries** — all use SQLAlchemy ORM with parameterized queries; no raw SQL string interpolation found
- **Password hashing** — bcrypt with per-user salts on both Teacher and Student models
- **OpenShift secret management** — `SECRET_KEY`, `DATABASE_URL`, and `TEACHER_REGISTRATION_TOKEN` are all injected via OpenShift `secretKeyRef` in deployment manifests, not hardcoded
- **Brute-force protection** — rate limiting on login endpoint (`20/minute`) plus failed-attempt lockout logic
- **Student session expiry** — 8-hour inactivity timeout enforced server-side on every session lookup

The following issues were found and fixed:
1. Overly permissive CORS configuration
The API had both `allow_origins=["*"]` and `allow_credentials=True` set simultaneously. This is dangerous because it allows any website to make API calls on behalf of a logged-in teacher — if a teacher visits a malicious page, that page could silently request all data from our API using the teacher's JWT cookie. Fixed by explicitly defining allowed origins for dev, staging, and production environments separately.
2. Sequential student session IDs
Students were assigned numeric session cookie IDs (1, 2, 3, ...). Using browser DevTools, a student could simply change their cookie value from e.g. 5 to 6 and gain access to another student's session. Fixed by replacing numeric IDs with tokens, making them impossible to guess.
3. Unauthenticated data enumeration via ID fallback
The endpoint `/api/my_sets/{code}/info` had a fallback that resolved sets by numeric ID when the code lookup failed. This meant anyone could loop from 1 to 100 and retrieve the first 100 exercise sets — including unique share links, descriptions, and teacher names — without any authentication. Fixed by removing the fallback entirely, as it was only used in tests.

## Accessibility — Color Contrast
> **Checked at release:** `0.1.23`  

All pages were audited using **[Accessible Web RAMP](https://accessibleweb.com/)**, a dedicated web accessibility testing platform. Every page in the application was checked individually and passed fully against the **WCAG 2.2 AA** standard.

WCAG 2.2 AA requires a contrast ratio of at least **4.5:1** for normal text and **3:1** for large text and UI components.

[View Changes](https://github.com/UH-Parsons-Project/parsons-code-lab/pull/452)

Areas covered:

- Body text against page background
- Button labels (primary, secondary, disabled states)
- Error and success messages
- Code block syntax highlighting
- Form labels and placeholder text

**Tool used:** [Accessible Web RAMP](https://accessibleweb.com/) — full page-by-page audit  
**Standard:** WCAG 2.2 AA  

## Accessibility — Keyboard Navigation
> **Checked at release:** `0.1.23`  
 
The full application was navigated using only the keyboard to verify that all functionality is reachable and operable.

[View Changes](https://github.com/UH-Parsons-Project/parsons-code-lab/pull/452)
 
Areas verified:
 
- All interactive elements (buttons, links, inputs, dropdowns) reachable via `Tab`
- Logical and predictable tab order throughout the page
- Focus indicator visible on all focused elements
- Forms submittable via `Enter`
- No keyboard traps (user can always `Tab` or `Escape` out, even when typing code)

**Known limitation:** Code blocks in the task view (and teacher side preview and create) are not movable by keyboard. Drag-to-move is mouse-only. This was reviewed and deemed not necessary compared to its implementation difficulty. 

## Notes for Future Developers
 
If you make changes to the UI — especially new components, updated color themes, or new interactive elements — please re-run all three checks above before releasing. Update this page with the new release version after verifying.
 