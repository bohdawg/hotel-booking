# Lab 1 — Requirements

## Use case diagram

![Use case diagram](use-case-diagram.svg)

Source: [use-case-diagram.puml](use-case-diagram.puml)

| Actor | Kind | What they want from the system |
|---|---|---|
| **Guest** | primary, a person | Make Reservation (find a free room for chosen dates and get a confirmed stay); Cancel Reservation (give up a stay before check-in). |
| **Receptionist** | primary, a person | Check In Guest (admit an arriving guest and assign a room); Check Out Guest (close the stay and free the room). |
| **Payment Provider** | supporting, an external system | The system uses it to charge the guest's payment in Make Reservation; its answer (paid or declined) decides whether the reservation becomes Confirmed. |
## Use case specification: UC1 Make Reservation

| Field | Content |
|---|---|
| **Primary actor** | Guest|
| **Level** | user goal |
| **Precondition** | The guest is signed in.|
| **Success guarantee** | A reservation with the status Confirmed is stored for this guest, this room and these dates. The payment for it is recorded. |

**Main success scenario**

1. Guest chooses the check-in date, the check-out date and the number of guests.
2. System checks that the dates are valid and shows the available rooms for these dates with the price of the whole stay.
3. Guest chooses a room and submits the reservation.
4. System checks that the chosen room is still available for these dates.
5. System stores the reservation with the status Pending.
6. System asks the Payment Provider to charge the guest for the stay.
7. Payment Provider confirms the payment.
8. System changes the status of the reservation to Confirmed.
9. System shows the guest the confirmed reservation.

**Extensions**

- **2a.** The check-out date is not after the check-in date, or the check-in date is in the past: System says which date is wrong. The use case continues at step 1.
- **2b.** No room is available for these dates: System says so and suggests changing the dates. The use case continues at step 1.
- **4a.** The room is no longer available (another guest reserved it a moment ago): System says so and shows the rooms that are still available. The use case continues at step 2.
- **6b.** The Payment Provider does not answer: System keeps the reservation Pending, tells the guest that the payment is not confirmed yet, and checks the payment again later. The use case ends.
- **7a.** The Payment Provider declines the payment: System tells the guest that the payment failed and keeps the reservation Pending. If it is not paid within 15 minutes, it is cancelled (BR-3). The use case ends.

**Words used above.** *Active reservation* — a reservation that is Pending, Confirmed or CheckedIn. *Available room* — a room with no active reservation for overlapping dates. *Overlapping dates* — two stays overlap if each begins before the other ends; the check-out day itself does not count as occupied.