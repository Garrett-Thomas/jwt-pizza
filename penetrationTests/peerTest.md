# JWT Pizza Penetration Test Report

**Peer 1:** Garrett — https://pizza.garywaters.click
**Peer 2:** `<name>` — https://pizza.`<peer2>`.click

**Peer attack date:** 2026-12-08

---

## Self attacks

### Peer 1: `<name>` — pizza.garywaters.click

#### Attack 1: Log in as anyone, no password needed

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 3 |
| Description | `getUser` looks up the user by email and only checks the password if one is sent, so a login request with no password is accepted for any account, including administrators. |
| Images | ![](images/01-Garrett.png) |
| Corrections | Require the password to match on login. |

#### Attack 2: Published administrator password

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 3 |
| Description | The database seeds a default administrator with well-known credentials that are published in the repository, so anyone can log in as admin. |
| Images | ![](images/02-Garrett.png) |
| Corrections | Remove the default administrator seed. |

#### Attack 3: Delete a franchise without logging in

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 3 |
| Description | `DELETE /api/franchise/:id` has no auth middleware, so any anonymous request can delete a franchise and its stores. |
| Images | ![](images/03-Garrett.png) |
| Corrections | Require admin or owner authorization to delete. |

#### Attack 4: SQL injection through pagination

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A03:2021 Injection |
| Severity | 1 |
| Description | The `limit` query parameter is concatenated into `LIMIT ${limit + 1}` instead of being bound, so arbitrary SQL can be injected into the statement. |
| Images | ![](images/04-Garrett.png) |
| Corrections | Coerce pagination parameters to integers before the query. |

#### Attack 5: Configuration published on /api/docs

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | `/api/docs` is unauthenticated and returns the database host, the factory URL and the full route inventory. |
| Images | ![](images/05-Garrett.png) |
| Corrections | Remove configuration from the docs endpoint. |

---

### Peer 2: `<name>` — pizza.`<peer2>`.click

#### Attack 1: `<short name>`

| Item | Result |
|---|---|
| Date | `<date>` |
| Target | pizza.`<peer2>`.click |
| Classification | `<OWASP category>` |
| Severity | `<0-4>` |
| Description | `<what was sent, what came back>` |
| Images | `![](images/self-p2-01.png)` — `<what the image shows>` |
| Corrections | `<what the peer changed>` |

#### Attack 2: `<short name>`

| Item | Result |
|---|---|
| Date | `<date>` |
| Target | pizza.`<peer2>`.click |
| Classification | `<OWASP category>` |
| Severity | `<0-4>` |
| Description | `<...>` |
| Images | `![](images/self-p2-02.png)` |
| Corrections | `<...>` |

#### Attacks 3–5

Repeat the record above for peer 2's other three attacks.

---

## Peer attacks

### Peer 1 attacks on Peer 2

#### Attack 1: Update any user's row by SQL injection

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza-service.abbiebarton.click |
| Classification | A03:2021 Injection |
| Severity | 3 |
| Description | `updateUser` interpolates the name and email from the request body into `SET name='${name}'`, so the name is SQL. Any user can rewrite other rows in the `user` table, including the administrator's password. |
| Images | ![](images/06-Garrett.png) |
| Corrections | Parameterize the update query. |

#### Attack 2: Someone else's email locks you out

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A04:2021 Insecure Design |
| Severity | 2 |
| Description | `user.email` has no uniqueness constraint and registration does not verify the address, so one address can be registered twice; login returns `rows[0]`, locking the second account out. |
| Images | ![](images/07-abbiebarton.png) |
| Corrections | Require unique emails on registration. |

#### Attack 3: Malformed bodies reach the database

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A04:2021 Insecure Design |
| Severity | 1 |
| Description | No route validates the shape of its request body, so wrong types are coerced and stored, missing fields reach the database driver as undefined, and references to nonexistent stores are accepted as orders. |
| Images | ![](images/08-abbiebarton.png) |
| Corrections | Validate request bodies. |

#### Attack 4: Registration and login are not throttled

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 2 |
| Description | Registration and login have no rate limit, lockout or delay, so accounts can be created in bulk and passwords guessed without being slowed down. |
| Images | ![](images/09-abbiebarton.png) |
| Corrections | Rate limit `/api/auth`. |

#### Attack 5: Stack traces in error responses

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | The default error handler returns `err.stack` to the client, exposing source paths, line numbers, SQL and column names — some of it without any credentials. |
| Images | ![](images/10-abbiebarton.png) |
| Corrections | Return a generic error, log the stack server side. |

---

### Peer 2 attacks on Peer 1

#### Attack 1: `<short name>`

| Item | Result |
|---|---|
| Date | `<date>` |
| Target | pizza.garywaters.click |
| Classification | `<OWASP category>` |
| Severity | `<0-4>` |
| Description | `<...>` |
| Images | `![](images/peer-p2-01.png)` |
| Corrections | `<what peer 1 changed>` |

#### Attacks 2–5

Repeat the record above. `<Peer 2 to fill in.>`

---

## Combined summary of learnings

- `<Peer 1>` Every attack started with the same mistake: the server trusted something the client sent — an email without a password, an id without an ownership check, a `limit` without a type, a name without escaping. None of the ten needed a tool beyond `fetch` and a text editor.
- `<Peer 1>` Severity and effort were inverted. The three grade-3 findings were all one-line requests; the two "safe by accident" cases (pagination, the token registry) took hours to check and were worth a grade 1.
- `<Peer 1>` Fixes were small — four commits, each under ten lines. Finding them was the work.
- `<Peer 1>` Unfixed findings are the honest part of the report: the SQL injection in `updateUser` is still open, and it is the one that turns a `1` into a `3` when combined with the database running as `root`.
- `<Peer 2>` `<...>`
- `<Both>` `<...>`

## Peer rating

⭐⭐⭐⭐⭐ Peer made a significant effort to both harden their website and attack yours.

`<Rating applied after the peer attack; delete the scale below.>`
⭐ no response · ⭐⭐ met and planned · ⭐⭐⭐ site was available · ⭐⭐⭐⭐ attacked your site · ⭐⭐⭐⭐⭐ significant effort both ways
