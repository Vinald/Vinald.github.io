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
| 7 | Standalone React frontend (optional) | Consuming your own API the way a real client would |

Stage 2 is the one with the most actual learning value, and a genuinely strong interview topic. Stage 7 is a demo layer on top of a finished backend, intentionally saved for last.

## The hard part: recognizing a patient without a shared ID

No single field is reliable alone. A national ID is often missing. A phone number is frequently shared across a whole household. Names vary in spelling. A birth date is sometimes only a birth year. So matching has to be probabilistic and multi-field, never "if field X matches, it's the same person."

The approach, roughly in the spirit of Fellegi-Sunter record linkage without the full statistical framework:

<div class="mermaid">
flowchart TD
    A[New registration at Clinic B] --> B[Blocking: narrow candidates cheaply]
    B --> C{nationalId present and equal?}
    C -->|Yes| D[Deterministic match]
    C -->|No| E[Weighted similarity scoring]
    E --> F{Score vs thresholds}
    F -->|High| D
    F -->|Middle| G[Possible match: human review queue]
    F -->|Low| H[New patient]
</div>

Blocking matters because without it, matching is O(n squared) and stops scaling past a few thousand patients. The scoring itself weighs family name and given name with Jaro-Winkler/Levenshtein (handles spelling variation), birth date exact-or-within-days, and phone and gender as low-weight tie-breakers rather than deciders on their own.

The middle "possible match" outcome is the actual design decision that matters here: the system says "I'm not sure" instead of guessing, and routes it to a records officer to confirm or reject. Confirmed matches get merged (losing record reassigned, never hard-deleted, so the audit trail survives), which is exactly the kind of workflow Stage 4's access roles and audit logs build on top of.

## Offline clinics, and what actually conflicts

Stages 1 through 3 are all pure creates: register a patient, add an encounter, order a lab. There's nothing to conflict over, since nothing can be edited twice. Stage 6 deliberately introduces exactly one editable field set (a patient's phone and national ID, via `PATCH /patients/{id}` with a JPA `@Version` column) specifically so there's something for two offline devices to genuinely disagree about.

A clinic with no connection queues its edits locally, then submits them as a batch once it's back online, each carrying a client-generated idempotency key and the client's own timestamp for when the edit actually happened, not when it finally reached the server. Two kinds of operations fall out of this:

- **New encounters** are pure creates. The only real risk is a dropped connection causing a retried batch to double-submit, which an idempotency ledger prevents.
- **Patient contact updates** carry the version the offline device last saw. If the server's version has moved on since, someone else changed that patient while this device was offline, that's a real conflict, and it is not applied blindly. It goes to a `SyncConflict` queue for a records officer to resolve: the same "don't guess, ask a person" philosophy as Stage 2's possible-match queue.

What Stage 6 deliberately does not handle: two offline devices both registering what might be the same *new* patient. That's not a version conflict on one row, it's two rows, which is Stage 2's job to catch when connectivity returns.

## Building it twice, on purpose

The first full pass through all seven stages is being built with AI assistance, with heavy inline comments explaining *why* code is structured the way it is, not just what it does. Once that reference build exists, the plan is to redesign and rebuild the system from scratch by hand, using the first version as a worked example rather than a copy-paste source. The point of the second pass isn't to produce working code twice, it's to internalize the design decisions well enough to defend them without the reference sitting open in another tab.

## Stack

Java 21, Spring Boot 3, Maven, MySQL, FHIR R4 via HAPI FHIR (run as its own server in Docker Compose, not embedded, since talking to a real FHIR server is the actual point of using FHIR), one modular application rather than microservices. The integration test suite runs the full stack with Testcontainers, real Flyway migrations and real Hibernate schema validation, with only the FHIR client mocked, covering one connected workflow end to end: register, visit, diagnosis, lab order, result, a noisy near-duplicate registration, review queue, confirmed merge, and the error cases around it.
