---
layout: post
title: "Building a Mini Health Information Exchange"
date: 2026-12-31
tags: [java, spring-boot, fhir, health-tech]
---

A patient visits Clinic A, gets a lab test, then months later walks into Clinic B across town. Does Clinic B know it's the same person? Can it see the earlier result? And at the end of the month, does the Ministry of Health get an accurate total that doesn't quietly double-count that one patient?

That's the exact gap [mini-hie](https://github.com/Vinald/mini-hie) exists to explore: a personal Java project simulating a small Health Information Exchange, the system in the middle that lets a patient be recognized across clinics, lets diagnoses and lab results be recorded in standard medical codes, and lets the Ministry get its monthly totals.

## Why build this instead of just reading about it

I wanted a deeper understanding of how the health sector fits together than reading about FHIR or patient matching ever gives you. So the project is built in seven stages, each one useful and demonstrable on its own, rather than one big bang at the end:

| Stage | Builds | Teaches |
|---|---|---|
| 1 | Patient registration and visits | How clinics work: FHIR `Patient` and `Encounter` |
| 2 | Patient matching across clinics | Why duplicate records are hard: spelling variations, missing IDs, shared phones |
| 3 | Diagnoses and lab orders/results | Medical coding: ICD-10 for diagnoses, LOINC for lab tests |
| 4 | Shared patient history | Consent, access roles, audit logs |
| 5 | Monthly reports to DHIS2 | How patient data becomes national statistics |
| 6 | Offline clinics that sync later | Conflict handling and unreliable internet |
| 7 | React frontend | Consuming your own API the way a real client would |

All seven stages are built: the backend has around 46 tests, including a Testcontainers MySQL integration test that walks one connected workflow end to end (register, visit, diagnosis, lab order, result, a noisy near-duplicate registration, review queue, confirmed merge, and the error cases around it). Stage 2 is the one with the most actual learning value, and a genuinely strong interview topic.

## The hard part: recognizing a patient without a shared ID

No single field is reliable alone. A national ID is often missing. A phone number is frequently shared across a whole household. Names vary in spelling. A birth date is sometimes only a birth year. So matching has to be probabilistic and multi-field, never "if field X matches, it's the same person."

The actual approach:

<div class="mermaid">
flowchart TD
    A[New registration at Clinic B] --> B[Blocking: same birth date OR same first 3 letters of family name]
    B --> C{nationalId present and equal?}
    C -->|Yes| D[Auto-match, indexed lookup]
    C -->|No| E[Jaro-Winkler weighted score]
    E --> F{Score vs thresholds}
    F -->|0.85+| D
    F -->|0.55 to 0.85| G[Possible match: human review queue]
    F -->|Below 0.55| H[New patient]
</div>

Blocking narrows candidates cheaply before scoring: without it, matching is O(n squared) and stops scaling past a few thousand patients. An exact national ID match skips scoring entirely via an indexed lookup. Otherwise, Jaro-Winkler similarity (Apache Commons Text) is weighted across fields: family name 0.35, birth date 0.30, given name 0.15, phone 0.15, gender 0.05, with partial credit when a birth date matches in year but not day.

The middle "possible match" outcome is the actual design decision that matters here: the system says "I'm not sure" instead of guessing, and routes it to a records officer to confirm or reject. On a confirmed merge, the older record survives, the newer record's encounters are reassigned to it, and the newer row is marked `merged_into_id` rather than deleted, so the audit trail survives. The reviewer is recorded from the logged-in account.

![mini-hie match review screen showing two candidate records side by side with per-field Jaro-Winkler scores](/assets/images/mini-hie-match-review.png)

The review screen above is what actually settles a "possible match": both candidate records side by side, with the per-field score that put them there, so confirming or rejecting is an informed decision, not a guess from a single number.

That reviewer-and-audit-log pattern is exactly what Stage 4 builds access roles on top of. Stage 4 also consent-guards individual encounter and lab-order lookups, not just the patient record itself, and adds admin account management (create, deactivate, reactivate), all audit-logged.

## Offline clinics, and what actually conflicts

Stages 1 through 3 are all pure creates: register a patient, add an encounter, order a lab. There's nothing to conflict over, since nothing can be edited twice. Stage 6 deliberately introduces exactly one editable field set (a patient's phone and national ID, via `PATCH /patients/{id}` with a JPA `@Version` column) specifically so there's something for two offline devices to genuinely disagree about.

A clinic with no connection queues its edits locally, then submits them as a batch once it's back online, each carrying a client-generated idempotency key and the client's own timestamp for when the edit actually happened, not when it finally reached the server. Two kinds of operations fall out of this:

- **New encounters** are pure creates. The only real risk is a dropped connection causing a retried batch to double-submit, which an idempotency ledger prevents.
- **Patient contact updates** carry the version the offline device last saw. If the server's version has moved on since, someone else changed that patient while this device was offline, that's a real conflict, and it is not applied blindly. It goes to a conflict queue for a records officer to resolve: the same "don't guess, ask a person" philosophy as Stage 2's possible-match queue.

What Stage 6 deliberately does not handle: two offline devices both registering what might be the same *new* patient. That's not a version conflict on one row, it's two rows, which is Stage 2's job to catch when connectivity returns.

## The frontend

Stage 7 is a React, TypeScript, and Vite frontend built with IBM Carbon, the same design system OpenMRS 3 uses. It covers clinical recording (visits, ICD-10 diagnoses and LOINC lab orders through search pickers, lab results), granting and revoking consent, contact edits, the match review queue, reports, sync conflicts, an audit log, and admin user management.

## Stack

Java 21, Spring Boot 3, Maven, MySQL, FHIR R4 via HAPI FHIR (run as its own server in Docker Compose, not embedded, since talking to a real FHIR server is the actual point of using FHIR), one modular application rather than microservices, and a React/TypeScript/Vite frontend with IBM Carbon.
