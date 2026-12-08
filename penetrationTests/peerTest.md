# JWT Pizza Penetration Test Report

**Peer 1:** Garrett Thomas — https://pizza.garywaters.click
**Peer 2:** Abbie Barton — https://pizza.abbiebarton.click

**Peer attack date:** 2026-12-08

---

## Self attacks

### Peer 1: Garrett — pizza.garywaters.click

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

### Peer 2: Abbie Barton — pizza.abbiebarton.click

#### Attack 1: Diner deletes a franchise

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 3 |
| Description | In Burp, logged in as admin and created a franchise, then logged in as a diner and used the diner's credentials to call the delete-franchise endpoint. It returned 200 even though a diner isn't an admin. |
| Images | ![](images/self-abbie-01.png) |
| Corrections | Locked down the admin endpoints so non-admins can't make admin-only calls, specifically the delete-franchise endpoint. |

#### Attack 2: Tampered tokens

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 1 |
| Description | Sent a create-franchise request to Repeater and tampered with the token three ways: removed it entirely, replaced it with `faketoken`, and deleted the last ~10 characters. All three returned 401 Unauthorized. |
| Images | ![](images/self-abbie-02.png) |
| Corrections | None needed — token validation is working correctly. |

#### Attack 3: SQL injection in update-user

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A03:2021 Injection |
| Severity | 3 |
| Description | Sent the auth-login request to Repeater and tried common SQL injection strings (`' OR '1'='1`, `admin@jwt.com'--`, and others from a SQLi cheat sheet) in the email and password fields. Login was parameterized, but the same approach against the update-user endpoint returned a 500 SQL syntax error, showing the query is injectable. |
| Images | ![](images/self-abbie-03.png) |
| Corrections | Locked down the update-user endpoint so input values aren't concatenated directly into SQL (parameterized queries). |

#### Attack 4: Login with an empty password

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 3 |
| Description | Sent the login request to Intruder and tried a list of candidate passwords. None of the guessed strings worked, but an empty string successfully logged in. |
| Images | (forgot to get an image of this one before the fix) |
| Corrections | Backend now rejects an empty password and returns a 400 error. |

#### Attack 5: Dastardly scan in CI

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.abbiebarton.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | Added the Dastardly scan to the GitHub Actions pipeline. It returned a clean scan, meaning the security issues Dastardly checks for are not present on JWT Pizza. |
| Images | ![](images/self-abbie-05.png) |
| Corrections | None needed — scan passed clean. |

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

#### Attack 1: Logging in with default admin credentials

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A07:2021 Identification and Authentication Failures |
| Severity | 3 |
| Description | Logged into admin using the default credentials published with the application. |
| Images | ![](images/peer2-01.png) |
| Corrections | Remove all default auth configurations from the database. |

#### Attack 2: Non-admin user deletes a franchise

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 3 |
| Description | A non-admin user was used to call the delete-franchise endpoint, and the store was deleted. |
| Images | ![](images/peer2-02a.png) ![](images/peer2-02b.png) |
| Corrections | Lock down all admin endpoints to check for the correct role and token. |

#### Attack 3: SQL injection to log in as admin

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A03:2021 Injection |
| Severity | 3 |
| Description | Used SQL injection in the login request to gain access to the administrator account. |
| Images | ![](images/peer2-03.png) |
| Corrections | Parameterize all login inputs so SQL injection doesn't work. |

#### Attack 4: Raw SQL errors and stack traces from update-user

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 3 |
| Description | Entered a single quote after the name, and the API returned a raw MySQL syntax error and stack trace, showing an unparameterized query in the update-user API path. |
| Images | ![](images/peer2-04.png) |
| Corrections | Return a generic error to clients, log verbose errors internally only, and use parameterized queries in the update-user path. |

#### Attack 5: Diner token editing the admin account

| Item | Result |
|---|---|
| Date | 2026-12-08 |
| Target | pizza.garywaters.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 1 |
| Description | Tried to edit the admin user's account with a diner user's token. The server returned 403 — a user can only edit their own account. |
| Images | ![](images/peer2-05.png) |
| Corrections | None — working correctly. |

---

## Combined summary of learnings

We learned the following:
* Jwt pizza has a lot of vulnerabilities, including sql injection.
* Never form a sql query with raw user input.
* some admin paths weren't protected
* validate schema assumptions against user supplied information
* no rate limits in the application
* duplicate user accounts were not protected against, leading to strange behavior.
* default accounts still on production site
* pizza factory path exposed in api docs
* raw unparsed error messages passed to user e.g. stack traces and sql errors

Overall learned that pen testing is useful, but very difficulto explore state
space in depth meaning that one must have intuition to uncover vulnerabilites.
Multi step exploits are also difficult to statically see as the programmer since
you never intended the program to work that way.

## Peer rating

⭐⭐⭐⭐⭐ Peer made a significant effort to both harden their website and attack yours.
