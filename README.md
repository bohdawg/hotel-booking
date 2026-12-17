# Hotel booking

**Hotel booking** is a system for a small hotel. It tracks room availability, manages reservations, and handles guest check-ins and check-outs. Guests use it to search for rooms, make a reservation, and view or cancel it. Receptionists use it to create and change reservations, assign rooms, check guests in and out, and update room statuses. Today many small hotels still do this with spreadsheets and phone calls: the same room is sometimes reserved by two guests for the same dates, and guest details are often entered with typos. The system keeps room statuses and reservations in one shared place, so guests can reserve reliably and receptionists can run the front desk without conflicts.
| | |
|---|---|
| **Author** | Леонідов Богдан, ІПЗ-32|
| **Roles** | Guest, Receptionist|
| **Main use case** | Make Reservation |
| **Entity with a life cycle** | Reservation: Pending, Confirmed, CheckedIn, CheckedOut, Cancelled |
| **External system** | Payment Provider|

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; the specification of one use case | [docs/1-requirements](docs/1-requirements/README.md) |
| 2 — Structure and data | class diagram; ERD; how one maps to the other | [docs/2-structure](docs/2-structure/README.md) |
| 3 — Behavior | one sequence diagram; one state machine with its state-event table | [docs/3-behavior](docs/3-behavior/README.md) |
| 4 — Architecture | C4 model: system context and container views; one decision record | [docs/4-architecture](docs/4-architecture/README.md) |
| 5 — Build and check | the code of the main use case, and the code compared with the models | [docs/5-build](docs/5-build/README.md) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

The rules of your subject area that the system must keep, whoever uses it.

| # | Rule |
|---|---|
| BR-1 | A room cannot have two active reservations (Pending, Confirmed or CheckedIn) for overlapping dates. |
| BR-2 | A reservation can be cancelled only before check-in, that is, while it is Pending or Confirmed.|
| BR-3| A Pending reservation that is not paid within 15 minutes is cancelled automatically.|
| BR-4| A Confirmed reservation whose check-in day has passed without a check-in is cancelled automatically. |