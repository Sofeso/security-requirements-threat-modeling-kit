# Threat Modeling Workshop Kit — STRIDE

A facilitation kit for running a 90-minute STRIDE threat-modeling workshop
against the same system used throughout this repo (Customer Account &
Authentication), including a worked example so a first-time facilitator
can see what a completed session actually produces.

## Before the workshop

- **Attendees**: 1 facilitator, 1 architect/tech lead for the system,
  2–4 engineers who work on it, 1 security SME if available (not
  required — this kit is designed to work without a dedicated security
  person in the room).
- **Pre-work**: attendees should have a data-flow diagram (DFD) of the
  system available — even a whiteboard photo is fine. If one doesn't
  exist, spend the first 15 minutes of the workshop drawing one together
  rather than skipping straight to STRIDE.
- **Materials**: this kit, the [security-requirements-catalogue.csv](security-requirements-catalogue.csv),
  and the [misuse-cases.md](misuse-cases.md) as seed content.

## Agenda (90 minutes)

| Time | Activity |
|---|---|
| 0:00–0:10 | Frame the session: what system are we modeling, what's explicitly in/out of scope for today |
| 0:10–0:25 | Walk the data-flow diagram together — every trust boundary (e.g. "browser → API," "API → database") is where STRIDE gets applied |
| 0:25–1:05 | STRIDE walkthrough per trust boundary (see worksheet below) — this is the bulk of the session |
| 1:05–1:20 | Prioritize findings (impact x likelihood, same scale as the risk register in [ai-governance-toolkit](../ai-governance-toolkit) — reusing one scale across governance artifacts keeps prioritization comparable) |
| 1:20–1:30 | Assign owners and next steps — an unowned finding from a threat-modeling session is a finding that will be forgotten |

## STRIDE worksheet

For each trust boundary, ask:

| STRIDE category | Question to ask | Worked example finding (this system) |
|---|---|---|
| **S**poofing | Can someone pretend to be a user or component they're not? | Attacker spoofs a legitimate user via credential stuffing (MC-01) |
| **T**ampering | Can data be modified in transit or at rest without authorization? | Session token tampering if signing/integrity checks are weak — flagged for follow-up code review, not yet a confirmed finding |
| **R**epudiation | Can an actor deny having performed an action, with no way to prove otherwise? | No audit log for password reset requests — a user could dispute ever requesting a reset with no log to check (addressed by LOG-01, extended to cover reset requests specifically) |
| **I**nformation Disclosure | Can data be exposed to someone not authorized to see it? | IDOR exposing another user's order data (MC-03) |
| **D**enial of Service | Can the system be made unavailable or degraded? | Login endpoint with no rate limiting can be resource-exhausted by a credential-stuffing script, even if it never succeeds at logging in (a DoS side-effect of MC-01, not just an auth-bypass risk) |
| **E**levation of Privilege | Can an actor gain more access than they should have? | Hidden admin endpoint reachable without a role check (MC-04) |

## Facilitation tips

- **Timebox each STRIDE category per trust boundary to 5 minutes.** If a
  category generates nothing in 5 minutes, move on — not every category
  applies to every trust boundary, and forcing findings produces noise.
- **"We already handle that" is not evidence.** If someone says a finding
  is already mitigated, write down *which control* (ideally a
  requirement ID from the catalogue) and confirm it in a follow-up test,
  don't just accept the claim and move on.
- **Capture findings even if the fix is obvious.** The point of the
  session is the recorded finding + owner + priority, not just the
  in-the-room "oh we should fix that" moment that everyone forgets by
  Friday.

## Output template

Copy this per workshop:

```
## Threat Model Session — [System Name] — [Date]

Attendees:
Trust boundaries covered:

### Findings

| # | Trust Boundary | STRIDE Category | Finding | Priority | Owner | Linked requirement/misuse case |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |
```

## Worked example output (from this system)

| # | Trust Boundary | STRIDE Category | Finding | Priority | Owner | Linked requirement/misuse case |
|---|---|---|---|---|---|---|
| 1 | Browser → Login API | Spoofing | No rate limiting allows credential stuffing | High | Auth team | AUTH-02, MC-01 |
| 2 | Browser → Login API | Denial of Service | Same unrated login endpoint can be resource-exhausted by scripted attempts | Medium | Auth team | AUTH-02, MC-01 |
| 3 | API → Order data | Information Disclosure | IDOR on `/api/orders/{id}` | Critical | Platform team | ACC-01, MC-03 |
| 4 | API → Admin functions | Elevation of Privilege | Admin endpoint has no server-side role check | Critical | Platform team | ACC-02, MC-04 |
| 5 | API → Password reset flow | Repudiation | No audit log entry for reset requests specifically (login events are logged, resets aren't) | Medium | Auth team | LOG-01 (extend scope) |
