# CivicBridge architecture

CivicBridge is a community record. It does **not** submit reports to any government authority.

## 1. System
React SPA (Vite) → Axios → Express `/api/v1` → services → Mongoose → MongoDB.
Images go through a storage adapter: local disk by default, Cloudinary if configured.

Request path: security headers, CORS, rate limit → auth → role check → Zod validation → controller (HTTP only) → service (business rules) → model.

### Decisions
- **JWT in an httpOnly, SameSite=Lax cookie**, so scripts cannot read it. Writes also check `Origin` against the allowed client (CSRF). `tokenVersion` on User revokes sessions.
- **Same-site deployment** (one domain, `/api` proxied) so the cookie works.
- **Votes are their own collection** with a unique index; `supportCount` is cached on Issue for sorting.
- **No paid maps.** Address is required; coordinates are optional, from browser geolocation.
- **Polling for notifications.** Simpler than WebSockets and enough at first.
- **Uploads** are limited to JPEG/PNG/WebP, 5 MB, verified by file signature; metadata is stripped (it can reveal a home location).

## 2. Database
All collections have `createdAt`/`updatedAt`.

| Model | Fields | Indexes and rules |
|---|---|---|
| User | name, email, passwordHash (never selected), role: citizen/moderator/admin, active, tokenVersion | unique email |
| Category | name, slug, description, active | unique slug; deactivate, don't delete |
| Issue | publicId (CB-XXXXXX), title, description, category, address, area, location (GeoJSON, optional), images[], severity: low/medium/high/critical, status, reporter, assignee, duplicateOf, supportCount, hidden | unique publicId; 2dsphere; {status,category,createdAt}; {supportCount}; text(title,description) |
| Comment | issue, author, body, hidden, flags[] | {issue,createdAt} |
| Vote | issue, user | unique {issue,user}; no voting on own report |
| StatusHistory | issue, from, to, note, actor | {issue,createdAt}; append-only |
| Notification | recipient, type, issue, message, readAt | {recipient,readAt,createdAt} |

Owners may edit or delete a report only while it is `reported`.

### Lifecycle
| From | Allowed to |
|---|---|
| reported | under_review, rejected |
| under_review | verified, rejected |
| verified | in_progress, rejected |
| in_progress | resolved |
| resolved, rejected | reopened |
| reopened | under_review |

`rejected` and `reopened` require an explanation. Moderators review, verify and reject; administrators can make any allowed transition.

### Duplicate suggestions
Candidates: same category, not resolved or rejected, within 200 m (or same area without coordinates). Rank by title word overlap (Jaccard), then distance. Suggestions never block submission.

## 3. API (`/api/v1`)
Success: `{ data, meta? }`. Error: `{ error: { code, message, details? } }`.
Access: P public, U signed in, M moderator or admin, A admin.

| Method and path | Access | Purpose |
|---|---|---|
| GET /health | P | Service status |
| POST /auth/register, /auth/login | P | Create account (always citizen), sign in |
| POST /auth/logout; GET /auth/me | U | Session |
| PATCH /users/me, /users/me/password | U | Profile |
| GET /issues | P | `q, category, status, severity, area, from, to, sort=new\|popular, page, limit≤50` |
| GET /issues/:id | P | Details and history, no private user data |
| POST /issues; GET /issues/mine | U | Report (multipart), own reports |
| PATCH, DELETE /issues/:id | U | Owner, while `reported` |
| POST /issues/duplicates | U | Suggestions |
| PUT, DELETE /issues/:id/support | U | Support, idempotent |
| GET /issues/:id/comments | P | Discussion |
| POST /issues/:id/comments | U | Comment |
| POST /comments/:id/flag | U | Flag |
| PATCH /comments/:id/visibility | M | Hide or restore |
| PATCH /issues/:id/status | M | Transition with note |
| PATCH /issues/:id/duplicate, /visibility | M | Link duplicate, hide |
| PATCH /issues/:id/assignee | A | Assign moderator |
| GET /notifications; PATCH /notifications/:id/read, /notifications/read-all | U | Inbox |
| GET /dashboard/citizen | U | Own statistics |
| GET /dashboard/moderator | M | Review queue |
| GET /dashboard/admin, /analytics, /activity | A | Totals, trends, audit |
| GET /users; PATCH /users/:id | A | Roles, deactivation |
| GET /categories | P | List |
| POST /categories; PATCH /categories/:id | A | Manage |

## 4. Frontend pages
| Route | Page | Access |
|---|---|---|
| / | Landing | P |
| /login, /register | Auth | P |
| /issues, /issues/:id | Explore, Details | P |
| /dashboard, /report, /my-reports | Citizen | U |
| /notifications, /profile | Account | U |
| /moderate | Moderator dashboard | M |
| /admin, /admin/users, /admin/analytics | Admin | A |
| * | 404 | P |

Design: Public Sans; ink `#14213D`, paper `#F7F8FA`, signal blue `#1D4ED8`, hazard amber `#F2A900`, resolved green `#15803D`. Colour is reserved mostly for status, always with a text label.

## 5. Roadmap
Each phase ends with passing tests and a successful build.
1. Setup (this delivery)
2. Models, seed, authentication, roles
3. Issue APIs, uploads, lifecycle, duplicates
4. Design system, landing page
5. Citizen workflows
6. Moderator and admin dashboards
7. Comments, support, notifications
8. Security review, tests, performance
9. README, API docs, CONTRIBUTING, conduct, security policy, licence, templates

## 6. Target structure
    server/src/{config,controllers,middleware,models,routes,services,validators,utils}
    server/tests
    client/src/{assets,components,pages,layouts,hooks,context,services,utils}
    docs/  .github/
Folders are added when they first have real code.
