# Digital Bank: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This page lists the procedures used and the checks that held. It is not a full account of the assessment: anything reportable goes only to the company, through its program.

---

## Overview

The business is a digital bank with separate services for private customers, companies and partners. Opening an account needed a local business registration, so this was a short assessment of what can be checked without logging in.

---

## Ground Rules

- Scope and rules read before any request
- No automated vulnerability scanners, brute force or denial of service
- No account opened and no false details given
- No phone numbers or real customer IDs used
- Bot protection was not bypassed; checks ran in a normal browser

---

## Procedures and Results

| Procedure | What was checked | Result |
|---|---|---|
| OAuth redirect address validation | Starting a login with foreign, lookalike and altered return addresses | All refused; only the registered address was accepted |
| OAuth client validation | Starting a login with an unknown client | Refused |
| Unauthenticated API access | Calling 13 read-only partner functions without logging in | No data returned |

**Not covered:** Everything behind a login: accounts, payments, documents and partner functions. The later steps of the login flow were not tested either.

---

## How Results Were Confirmed

- **Control first.** Where possible, the action was shown to work for its rightful owner before it was tried from elsewhere.
- **Content over status codes.** The check was whose data came back and whether anything changed.
- **Inconclusive is not secure.** Tests that proved nothing either way are left out of the table.

---

## Lessons for Similar Systems

1. Compare return addresses exactly, before the login starts.
2. Refuse unauthenticated requests at the gateway, and still check ownership in the application.
3. Always send one legitimate request first: a block page can look like a secure result.

---

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
