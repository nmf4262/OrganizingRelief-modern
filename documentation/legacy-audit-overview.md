# Legacy Audit Overview

## Purpose

This audit captures the current behavior of the legacy `TurboGearsPractice` app so the modernization effort can rebuild from observed behavior instead of guesses.

## Source Inventory Reviewed

- `TurboGearsPractice/main.py`
- `TurboGearsPractice/setUp/rootController.py`
- `TurboGearsPractice/setUp/myTables.py`
- `TurboGearsPractice/setUp/config.py`
- `TurboGearsPractice/setUp/municipalities.py`
- `TurboGearsPractice/setUp/urgencyRatingWeights.py`
- `TurboGearsPractice/pages/*.xhtml`

## Current Stack

- Python 3.9
- TurboGears 2 with Kajiki templates
- SQLAlchemy ORM
- PostgreSQL
- Google Maps JavaScript API

## Legacy App Shape

- One TurboGears controller owns routing, request parsing, validation, persistence, authorization checks, status transitions, and urgency recalculation.
- Templates are server-rendered XHTML pages with HTML forms posting directly back to controller methods.
- SQLAlchemy models and engine setup live in one file.
- Municipality urgency is both initialized at startup and incrementally updated during request handling.

## Main Functional Areas

- citizen sign-up and login
- provider sign-up and login
- emergency call submission
- citizen/provider call history
- provider response workflow
- hub create/update/delete
- municipality overview pages
- global chat and municipality chat
- vulnerability map and municipality search

## Key Observed Role Model

- Citizen is represented by `User.orgName == 'None'`.
- Provider is represented by any other `User.orgName` value.
- No dedicated role enum or permission layer exists.

## Session State In Use

- `session['name']`
- `session['email']`
- `session['calls']`
- `session['orgName']`
- `session['municipality']`

These values are treated as trusted application state and drive navigation, dashboard display, and role-specific behavior.

## Urgency Model Summary

Weights defined in `setUp/urgencyRatingWeights.py`:

- `num_call_weight = 0.6`
- `urg_weight = 0.2`
- `stat_weight = 0.2`
- `max_calls = 10`

Municipality urgency is influenced by:

- number of calls in a municipality
- each call's urgency score
- each call's status-derived score

## Current Status Vocabulary

- `Not seen`
- `Seen`
- `Arrived`
- `NeedHelp`
- `NeedCriticalHelp`
- `Resolved`

`Resolved` is used in response/update forms but resolved calls are deleted instead of stored with a final status.

## Deliverables in This Folder

- `behavior-inventory.md`
- `entity-map.md`
- `migration-risks.md`
- `open-questions-and-parity-gaps.md`
