# Security Requirements & Threat Modeling Kit

A security requirements catalogue, a matched set of misuse cases, and a
STRIDE threat-modeling workshop kit — all anchored to one concrete system
(a customer account & authentication service) so a requirement, its abuse
scenario, and its workshop finding are traceable to each other, not three
separate documents that happen to share a topic.

## Contents

| File | What it is |
|---|---|
| [security-requirements-catalogue.csv](security-requirements-catalogue.csv) | 14 testable requirements across Authentication, Session Management, Access Control, Input Validation, Data Protection, and Logging — each with a verification method and the risk if absent |
| [misuse-cases.md](misuse-cases.md) | 6 misuse cases (credential stuffing, session hijacking, IDOR, privilege escalation, SQL injection, stale reset tokens), each paired with the requirement(s) that mitigate it and any honestly-disclosed residual risk |
| [threat-modeling-workshop-kit.md](threat-modeling-workshop-kit.md) | A 90-minute STRIDE workshop facilitation guide, worksheet, and a fully worked example output |

## Why these three together

A requirements catalogue without misuse cases reads as an arbitrary
checklist ("why do we need this?"). Misuse cases without a threat-modeling
process are a one-time analysis that goes stale. Here, each piece points to
the others:

- **ACC-01** (requirement) exists specifically to stop **MC-03** (misuse
  case: IDOR), which is exactly **Finding #3** in the workshop kit's worked
  threat-modeling session.
- Several requirements explicitly note **residual risk** even when
  satisfied (e.g. AUTH-02's rate limiting doesn't fully stop distributed
  credential stuffing) — a catalogue that implies every requirement, once
  met, eliminates all risk is misleading.

## Reusing this for a different system

1. Replace the system context (customer account & authentication) with
   your own — the requirement categories (Authentication, Access Control,
   Input Validation, Data Protection, Logging) are broadly reusable, but
   the specific requirements should be re-derived for your actual
   architecture, not copied uncritically.
2. Write misuse cases for *your* system's actual attack surface — the
   ones here are illustrative of the pattern, not an exhaustive list for
   any real system.
3. Run the STRIDE workshop against your own data-flow diagram — the
   worked example's findings are what this specific illustrative system
   produced, not a generic checklist of findings every system has.

## License

Licensed under [CC BY 4.0](LICENSE) — reuse and adapt freely, including
commercially, with attribution.

## Disclosure

Drafted with AI assistance (Claude) and reviewed by a human before
publishing. All CSV files were validated for correct syntax before
publishing.
