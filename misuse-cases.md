# Misuse Cases — Customer Account & Authentication

Each misuse case is paired with the legitimate use case it threatens and
the security requirement(s) from
[security-requirements-catalogue.csv](security-requirements-catalogue.csv)
that mitigate it — the point of a misuse case is to make an abuse scenario
concrete enough to design and test against, not just to note "attackers
might attack this."

## MC-01 — Credential stuffing against login

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-01: Registered user logs in with email + password |
| **Actor (misuser)** | Automated attacker with a list of email/password pairs leaked from an unrelated breach |
| **Goal** | Gain access to accounts where the user reused a password from another breached service |
| **Method** | Script submits thousands of email/password combinations against the login endpoint, checking for successful authentication |
| **Precondition** | Login endpoint has no rate limiting or lockout |
| **Mitigated by** | AUTH-02 (rate limiting/lockout), AUTH-03 (MFA on privileged accounts limits blast radius even if a password succeeds) |
| **Residual risk if mitigated** | Distributed attacks (many source IPs) can partially evade per-IP rate limiting — pair AUTH-02 with anomaly detection (e.g. impossible-travel login alerts) for full coverage; noted as a gap, not solved by AUTH-02 alone |

## MC-02 — Session hijacking via captured token after logout

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-02: User logs out to end their session on a shared/public computer |
| **Actor (misuser)** | Someone with physical access to the same device shortly after the legitimate user, or an attacker who captured the session token via network interception |
| **Goal** | Continue acting as the logged-out user |
| **Method** | Replay the previously-captured session token against the API after the legitimate user believes they've logged out |
| **Precondition** | Session tokens are only cleared client-side (e.g. removed from browser storage) but remain valid server-side |
| **Mitigated by** | AUTH-05 (server-side session invalidation on logout), DATA-02 (TLS prevents network interception of the token in the first place) |

## MC-03 — Insecure Direct Object Reference (IDOR) to view another user's data

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-03: User views their own account/order/profile details via a URL like `/api/orders/{id}` |
| **Actor (misuser)** | Any authenticated user, opportunistically or systematically |
| **Goal** | View or modify another user's data by changing the `{id}` in the URL |
| **Method** | Increment or guess the ID parameter while authenticated as themselves, with no ownership check on the server |
| **Precondition** | Server checks "is this user authenticated?" but not "does this user own this specific resource?" |
| **Mitigated by** | ACC-01 (server-side ownership verification on every request) |
| **Residual risk if mitigated** | If resource IDs are still sequential/guessable, an attacker can still detect *that* other records exist (e.g. total order count) even without accessing their content — consider non-sequential IDs (UUIDs) as defense in depth, not a substitute for ACC-01 |

## MC-04 — Privilege escalation via hidden admin endpoint

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-04: Administrator accesses admin-only functions through an admin dashboard not shown to regular users |
| **Actor (misuser)** | Regular authenticated user who discovers or guesses an admin API endpoint (e.g. from client-side JavaScript, API documentation, or brute-forcing common paths) |
| **Goal** | Perform administrative actions (e.g. modify another user's account, view all users' data) without administrative privileges |
| **Method** | Call the admin API endpoint directly, bypassing the admin dashboard UI that would normally be the only way a legitimate admin reaches it |
| **Precondition** | Access control is enforced only by hiding the UI element, not by checking the caller's role/permission server-side on the endpoint itself |
| **Mitigated by** | ACC-02 (server-side role/permission check on every admin request) |

## MC-05 — SQL injection via a search or filter field

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-05: User searches their order history by entering a keyword |
| **Actor (misuser)** | Attacker probing input fields for injectable database queries |
| **Goal** | Extract, modify, or delete data beyond what the search feature is meant to expose |
| **Method** | Submit SQL metacharacters/payloads (e.g. `' OR '1'='1`) in the search field, observing application behavior for signs the input reached a database query unsanitized |
| **Precondition** | Search query is built via string concatenation of user input into SQL, rather than parameterized queries |
| **Mitigated by** | INPUT-01 (parameterized queries/ORM) |

## MC-06 — Account takeover via a leaked, long-lived password reset link

| Field | Detail |
|---|---|
| **Legitimate use case** | UC-06: User requests a password reset link via email after forgetting their password |
| **Actor (misuser)** | Someone with access to the user's email inbox at any point after the reset was requested (e.g. a shared/compromised email account, or the email is exposed by a separate mail-provider breach) |
| **Goal** | Take over the account using a stale reset link the legitimate user requested but never used, days or weeks earlier |
| **Method** | Use the still-valid reset link to set a new password and lock the legitimate user out |
| **Precondition** | Reset tokens don't expire, or remain valid after being used once |
| **Mitigated by** | AUTH-04 (1-hour expiry, single-use tokens) |

## Using these misuse cases in a workshop

Each misuse case above is written to be walked through live in the
[threat-modeling-workshop-kit.md](threat-modeling-workshop-kit.md)
STRIDE session — they're the seed content for the "Spoofing" and "Elevation
of Privilege" categories in that workshop's worked example.
