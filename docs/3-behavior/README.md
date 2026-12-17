# Lab 3 — Behavior

## Sequence diagram of UC1 Make Reservation

```mermaid
sequenceDiagram
actor Guest
participant Web as Web App
participant API
participant DB as Database
participant PP as Payment Provider

Note over Guest,Web: steps 1–2 are not drawn: the guest has chosen the dates and sees the available rooms
Guest->>Web: choose a room and submit the reservation
Web->>API: POST /reservations
API->>DB: in one transaction: check that the room is available, insert the reservation (Pending)
DB-->>API: result
alt the room is no longer available (4a)
  API-->>Web: 409 Conflict
  Web-->>Guest: says so and shows the rooms that are still available
else the room is available
  API->>PP: charge the guest for the stay
  alt the Payment Provider does not answer (6a)
    PP--xAPI: no answer within the timeout
    API-->>Web: 202 Accepted, the payment is not confirmed yet
    Web-->>Guest: tells that the payment is not confirmed yet
  else the Payment Provider declines (7a)
    PP-->>API: declined
    API-->>Web: 402 Payment Required
    Web-->>Guest: tells that the payment failed
  else the Payment Provider confirms (7)
    PP-->>API: paid
    API->>DB: set the status Confirmed, record the payment
    DB-->>API: saved
    API-->>Web: 201 Created, with the reservation
    Web-->>Guest: shows the confirmed reservation
  end
end
```

| Use case | In the diagram |
|---|---|
| step 3: the guest chooses a room and submits | `choose a room and submit the reservation`, `POST /reservations` |
| steps 4–5: the system checks the room and stores the reservation as Pending | the message to the database: check and insert in one transaction |
| extension 4a: the room is no longer available | the first branch of the outer `alt`: 409 Conflict |
| step 6: the system asks the Payment Provider to charge the guest | `charge the guest for the stay` |
| extension 6a: the Payment Provider does not answer | the first branch of the inner `alt`: 202 Accepted |
| extension 7a: the Payment Provider declines the payment | the second branch of the inner `alt`: 402 Payment Required |
| steps 7–9: the payment is confirmed, status Confirmed, the guest sees the reservation | the third branch of the inner `alt`: `paid`, update, 201 Created |

## State machine of Reservation

```mermaid
stateDiagram-v2
direction LR
[*] --> Pending : makeReservation
Pending --> Pending : paymentDeclined / record the declined payment
Pending --> Confirmed : paymentSucceeded / record the payment
Pending --> Cancelled : cancel
Pending --> Cancelled : after(15 min) [no successful payment]
Confirmed --> Cancelled : cancel
Confirmed --> Cancelled : after(check-in day has passed) [the guest has not arrived]
Confirmed --> CheckedIn : checkIn [today is the check-in date] / record the receptionist
CheckedIn --> CheckedOut : checkOut
CheckedOut --> [*]
Cancelled --> [*]
```

The five states are the five values of `ReservationStatus` in Lab 2. Guards: the payment timeout (BR-3), the check-in date, and the no-show rule (BR-4, see finding F1).

## State-event table

The event `makeReservation` creates the reservation and has no column.

| State \ Event | paymentSucceeded | paymentDeclined | cancel | after(15 min) | checkIn | checkOut | after(check-in day has passed) |
|---|---|---|---|---|---|---|---|
| **Pending** | → Confirmed / record the payment | stays Pending / record the declined payment | → Cancelled | → Cancelled | reject (not paid yet) | reject | n/a |
| **Confirmed** | ignore (repeated notification) | ignore | → Cancelled | n/a | → CheckedIn, if today is the check-in date; else reject | reject | → Cancelled (F1) |
| **CheckedIn** | ignore | ignore | reject (BR-2) | n/a | reject | → CheckedOut | n/a |
| **CheckedOut** | ignore | ignore | reject | n/a | reject | reject | n/a |
| **Cancelled** | ignore / refund the payment (F2) | ignore | ignore (pressed twice) | n/a | reject | reject | n/a |

`n/a`: the timers run only while the reservation is in the state they belong to: the 15-minute timer in *Pending*, the no-show timer in *Confirmed*.

## Findings

| # | Cell | What the table showed | Decision |
|---|---|---|---|
| F1 | Confirmed × after(check-in day has passed) | The first diagram had no way out of *Confirmed* for a guest who never arrives. As *Confirmed* is an active reservation, the room would stay blocked for these dates forever (BR-1). | New transition *Confirmed → Cancelled* when the check-in day has passed and nobody checked in. New rule BR-4: a Confirmed reservation whose check-in day has passed without a check-in is cancelled automatically. |
| F2 | Cancelled × paymentSucceeded | The Payment Provider did not answer (6a), the 15 minutes passed, the reservation was cancelled, and then the payment arrived. The guest paid for a stay that does not exist, and the room may already be taken. | Ignore the event for the reservation, but refund the payment. The code must check the current state at the moment the payment arrives. |

## Tests that follow

- TC1: in *Pending*, `paymentSucceeded` leads to *Confirmed*.
- TC2: in *Cancelled*, `paymentSucceeded` changes nothing and a refund is requested (F2).
- TC3: in *CheckedIn*, `cancel` is rejected and the status stays *CheckedIn* (BR-2).
