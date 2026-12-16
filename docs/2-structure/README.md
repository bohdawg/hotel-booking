# Lab 2 — Structure and data

## Class diagram (domain model)

```mermaid
classDiagram
  direction LR
  class Guest {
    firstName
    lastName
    phoneNumber
    email
  }
  class Receptionist {
    firstName
    lastName
    phoneNumber
    email
  }
  class Room {
    number
    capacity
    type : RoomType
    pricePerNight
  }
  class Reservation {
    checkInDate
    checkOutDate
    numberOfGuests
    status : ReservationStatus
  }
  class Payment {
    amount
    paidAt
    status : PaymentStatus
  }
  class ReservationStatus {
    <<enumeration>>
    Pending
    Confirmed
    CheckedIn
    CheckedOut
    Cancelled
  }
  class PaymentStatus {
    <<enumeration>>
    Pending
    Paid
    Declined
  }
  class RoomType {
    <<enumeration>>
    Standard
    Deluxe
    Suite
  }
  Guest "1" -- "0..*" Reservation : makes
    Reservation "0..*" -- "1" Room : is for
    Reservation "1" -- "0..*" Payment : is paid by
    Receptionist "0..1" -- "0..*" Reservation : checks in
    Reservation ..> ReservationStatus
    Payment ..> PaymentStatus
    Room ..> RoomType
```

How to read it:

- **makes.** A guest makes zero or more reservations; a reservation is made by exactly one guest.
- **is for.** A reservation is for exactly one room; a room has zero or more reservations (not at the same time, see the rule below).
- **is paid by.** A reservation is paid by zero or more payments (it has none while *Pending* and may have several attempts if the first one is declined); a payment belongs to exactly one reservation.
- **checks in.** A receptionist checks in zero or more reservations; a reservation is checked in by at most one receptionist (none before the check-in).

A rule that the diagram cannot show: a room has no two active reservations (*Pending*, *Confirmed* or *CheckedIn*) for overlapping dates (BR-1).

## ERD
```mermaid
erDiagram
guests ||--o{ reservations : makes
rooms ||--o{ reservations : "is for"
reservations ||--o{ payments : "is paid by"
receptionists |o--o{ reservations : "checks in"

guests {
integer id PK
text first_name
text last_name
text phone_number
text email
}
receptionists {
integer id PK
text first_name
text last_name
text phone_number
text email
}
rooms {
integer id PK
text number UK
integer capacity
text type
real price_per_night
}
reservations {
integer id PK
integer guest_id FK
integer room_id FK
integer receptionist_id FK
date check_in_date
date check_out_date
integer number_of_guests
text status
}
payments {
integer id PK
integer reservation_id FK
real amount
timestamp paid_at
text status
}
```

## From the class diagram to the ERD

| In the class diagram | In the ERD | Rule used |
|---|---|---|
| class `Guest`, `Room`, `Reservation`, `Payment`, `Receptionist` | tables `guests`, `rooms`, `reservations`, `payments`, `receptionists`, each with `id PK` | a class becomes a plural snake_case table with a primary key |
| attribute `checkInDate` | column `reservations.check_in_date` (date) | an attribute becomes a column with a type |
| `Guest "1" -- "0..*" Reservation` | `reservations.guest_id` FK | one-to-many: the foreign key is on the "many" side |
| `Reservation "0..*" -- "1" Room` | `reservations.room_id` FK | one-to-many: the foreign key is on the "many" side |
| `Reservation "1" -- "0..*" Payment` | `payments.reservation_id` FK | one-to-many: the foreign key is on the "many" side |
| `Receptionist "0..1" -- "0..*" Reservation` | `reservations.receptionist_id` FK, may be empty | one-to-many; `0..1` makes the column optional |
| `status : ReservationStatus`, `type : RoomType` | text columns `status` and `type` | an enumeration becomes a text column with a fixed list of values |
| the price of the whole stay shown to the guest | no column | a derived value is computed by a query, not stored ||

**A rule the ERD cannot express — and where it will be enforced:**

- **BR-1: a room has no two active reservations for overlapping dates.** A foreign key cannot compare dates of two rows. Enforced in the code of UC1, step 4 (the check of availability), inside one database transaction together with the storing of the reservation in step 5, so that two guests cannot both pass the check.
- **The check-out date is after the check-in date.** Enforced in the database by a CHECK constraint on `reservations`, and in the code in UC1, step 2 (extension 2a).
- **The number of guests cannot exceed the room's capacity (and must be greater than zero).** Enforced in the code of UC1, steps 1–2 (and/or a positive check on number_of_guests).
- **Only valid status transitions are allowed (including BR-3: an unpaid Pending reservation is cancelled after 15 minutes).** A plain text/enum column does not restrict state transitions or time-based cancellation. Enforced in the application code (steps 5–8 and extension 7a) and a scheduled check for the 15-minute timeout.
