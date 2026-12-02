# Library design exercises

## 1. Noun–verb analysis

### Candidate classes

- Item: stores the title and unique catalogue number.
- LoanableItem: stores the loan period and manages loans and holds.
- Book and DVD: loanable items with periods of 21 and 7 days.
- ReferenceItem: an item that cannot be borrowed.
- Member: identifies a member and supports borrowing and hold requests.
- Librarian: adds items and waives late fees.
- Catalogue: stores and finds items, enforcing unique catalogue numbers.
- Loan: records the borrower and borrowing and due dates.
- Hold: records a member's dated request for an item.

Title, catalogue number, member number, loan period, and late fee are
attribute values rather than separate classes. "Library" describes the
overall system; Catalogue manages its collection of items.

### Responsibilities

- Member initiates borrowing and hold requests.
- LoanableItem checks availability and creates a Loan when borrowed.
- LoanableItem checks that an item is on loan before recording a Hold.
- Catalogue finds items and rejects duplicate catalogue numbers.
- Librarian delegates adding items to Catalogue.
- Librarian delegates clearing a late fee to Member.

### Design choices

Item contains the state common to all items. LoanableItem extends Item
and implements Borrowable. ReferenceItem extends Item without implementing
Borrowable, so it does not expose borrowing operations.

Book and DVD share borrowing behaviour but have different loan periods.
Separate subclasses make these categories explicit. An alternative is a
single concrete LoanableItem with medium and loan-period fields.

Member and Librarian have no shared state or behaviour required by the
specification, so this design does not introduce a Person superclass.
If someone can be both, separate roles avoid forcing exclusive types.

## 2. Scenario: a member places a hold

Assume the member is logged in and has selected a catalogue number.

1. Catalogue.findItem locates the item.
2. The application checks that the item implements Borrowable.
   Reference-only items cannot receive this request.
3. Member.placeHold delegates to the item's placeHold operation.
4. LoanableItem.isOnLoan checks whether a current Loan exists.
   If none exists, the request is rejected without creating a Hold.
5. LoanableItem creates a Hold linked to the requesting Member and itself,
   records its timestamp, and adds it to its ordered holds.
6. The application confirms the request. The existing Loan is unchanged.

This walkthrough requires item lookup, current-loan information, and
stored holds. All are represented in the diagram.

Duplicate-hold, expiry, and notification rules require further requirements.

### Who knows whether an item is on loan?

Chosen approach: LoanableItem knows through its optional current Loan.
This keeps borrowing and hold checks close to the item, but global loan
queries and history would require additional support.

Alternative: a LoanRegistry or circulation service tracks loans by item.
This supports global queries and history, but item operations must consult
the service consistently. Maintaining a separate on-loan flag as well
could produce contradictory state.

## 3. Use case: Reserve a study room

**Primary actor:** Student.

**Preconditions:** The student is signed in and has selected a room,
date, and time interval. The room is not guaranteed to remain available.

**Trigger:** The student submits a reservation request.

**Success outcome:** A reservation is recorded for the student’s chosen
room and interval, with no overlapping reservation. Confirmation is displayed.

### Main success scenario

1. The student submits the selected room, date, and interval.
2. The system validates the selection and checks availability.
3. The system records the reservation, ensuring that no conflicting
   reservation can be accepted between checking and saving.
4. The system displays confirmation with the room, date, and interval.

### Extension: Room becomes unavailable

At steps 2–3, another reservation has taken the requested interval.
The system creates no reservation for this request, explains that the room
is unavailable, and lets the student choose another room or interval.

### Extension: Saving fails

At step 3, the system cannot save the reservation.
It leaves no partial reservation, tells the student the booking was not
completed, and permits a retry. No success confirmation is displayed.