# Project Plan: itssaja

## Problem and Users
Buying daily needs from a store requires customers to know which items are available and how much they cost, while store staff need an easy way to keep the item list up to date. itssaja is a simple terminal shopping app, for resolving ITS student daily problem.

| User | Description |
|-------|--------------------------------------------------|
| Admin | Store manager. Manages the items in the store. |
| User | Customer. Browses and buys items. |

## Scope
| Role | Features |
|-------|------------------------------------------------|
| All | Log in, view items |
| User | Sign up, buy item |
| Admin | Add item, delete item |

- Only users can sign up. There is no admin sign up.
- The admin account is a superadmin account, created automatically when the app is first deployed.
- All features except sign up require the user to be logged in.

## SDLC Method
Waterfall. The features are small and clear from the start, and each step (requirements, use case, design, code, test) can be finished once before the next one starts.

## Members and Tasks
| Member | Tasks |
|-------------|-----------------------------------------|
| Yudith | Design, testing, code |
| Dafa | Requirements, use case, code |

Both members write code and review or adding on each other's documents.

## Schedule
| Day | Step | Output |
|-------|--------------|----------------------------------------|
| 1 | Plan | 01_plan.md |
| 2-3 | Requirements | 02_requirements.md, 03_use_case/ |
| 4-5 | Design | 04_design.md |
| 6-9 | Code | src/, README.md |
| 9-11 | Test | 05_testing.md |
| 12 | Submit | Final check, slides.pdf |
