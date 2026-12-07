# Chapter 8 — Written Exercises

Diagram for Questions 1 and 2:
[plantuml/exercises/library-uml-starter.puml](../plantuml/exercises/library-uml-starter.puml)

## Question 1: Noun–verb analysis and a UML class diagram

### 1. Nouns → candidate classes

Nouns in the specification:

> library, members, items, title, catalogue number, books, DVDs, three weeks,
> one week, reference-only items, member number, hold, loan, librarians,
> catalogue, late fee

| Noun | Decision | Reason |
| --- | --- | --- |
| library | **class** `Library` | The entry point that members log in to; holds the catalogue and the members. |
| item | **class** `Item` (abstract) | Common supertype: every item has a title and a catalogue number. |
| book | **class** `Book` | A kind of borrowable item. |
| DVD | **class** `DVD` | A kind of borrowable item. |
| reference-only item | **class** `ReferenceItem` | An item that cannot be borrowed. |
| member | **class** `Member` | Logs in, borrows, places holds, owes late fees. |
| librarian | **class** `Librarian` | Adds items and waives late fees. |
| hold | **class** `Hold` | Must be remembered over time and links a member to an item. |
| catalogue | **class** `Catalogue` | The collection of items that librarians add to and members search. |
| title | rejected → attribute of `Item` | A plain value. |
| catalogue number | rejected → attribute of `Item` | A plain value; it is the item's unique key. |
| member number | rejected → attribute of `Member` | A plain value used to log in. |
| three weeks / one week | rejected → `loanPeriodDays` value | Values that set the loan period, not types. |
| late fee | rejected → attribute of `Member` | A plain amount. |
| loan / "on loan" | rejected for now → state of the item (`borrower`) | See the trade-off in Question 2. |

### 2. Verb phrases → responsibilities

| Verb phrase | Responsibility | Class |
| --- | --- | --- |
| borrow items | `borrow(member)` | `Borrowable` / `BorrowableItem` (asked by `Member.borrow`) |
| can be borrowed for N weeks | `getLoanPeriodDays()` | `Borrowable` / `BorrowableItem` |
| cannot be borrowed at all | (absence of `borrow`) | `ReferenceItem` does not implement `Borrowable` |
| log in with a member number | `logIn(memberNumber)` | `Library` |
| place a hold on an item | `placeHold(member)` | `BorrowableItem` (asked by `Member.placeHold`) |
| currently on loan | `isOnLoan()` | `BorrowableItem` |
| add new items to the catalogue | `addItem(item)` | `Catalogue` (asked by `Librarian.addItem`) |
| waive a member's late fee | `waiveLateFee(member)` | `Librarian` (sets the fee on `Member`) |

### 3. Inheritance vs. interface

- **Book vs. DVD.** They differ only in the loan period, so the period is a
  **field** (`loanPeriodDays`) of `BorrowableItem`. `Book` and `DVD` remain thin
  subclasses that pass 21 or 7 to the constructor. They are kept because the
  specification names them and they may later get type-specific data
  (author, ISBN, running time). If that never happens, one `BorrowableItem`
  class with a `type` field would be enough.
- **Reference-only vs. borrowable.** Borrowing is a capability that only some
  items have, so it is an **interface** `Borrowable`. `BorrowableItem` extends
  `Item` and implements `Borrowable`. `ReferenceItem` extends `Item` only, so
  calling `borrow` on a reference item does not even compile. That is better
  than giving every `Item` a `borrow` method that throws for reference items.
- **Member vs. Librarian.** Both are people known to the library, so they share
  an abstract `LibraryUser` with a `name`. The specification does not say
  whether librarians log in or borrow items. So the shared supertype holds only
  the name, and `logIn` stays with members. If librarians turned out to be
  members as well, `Librarian extends Member` would be the alternative.

### 4. UML class diagram

See [library-uml-starter.puml](../plantuml/exercises/library-uml-starter.puml).
Summary:

```
Item <|-- BorrowableItem      Borrowable <|.. BorrowableItem
BorrowableItem <|-- Book      BorrowableItem <|-- DVD
Item <|-- ReferenceItem
LibraryUser <|-- Member       LibraryUser <|-- Librarian
Library *-- Catalogue         Library o-- * Member
Catalogue o-- * Item          BorrowableItem --> 0..1 Member (borrower)
BorrowableItem o-- * Hold     Member o-- * Hold
Hold --> Member               Hold --> Borrowable
```

## Question 2: Scenario walk-through

> A member places a hold on an item that is currently on loan.

### First pass

1. **Member logs in.** `Library.logIn(memberNumber)` finds the `Member` in its
   `members` map. Collaborators: `Library`, `Member`.
2. **Member finds the item.** `Library.getCatalogue().findItem(catalogueNumber)`
   returns an `Item`. Collaborators: `Library`, `Catalogue`.
3. **Member asks to place the hold.** `Member.placeHold(item)` needs a
   `Borrowable`, but step 2 returned a plain `Item`.
   **Gap:** nothing can tell whether the item found is holdable. Reference-only
   items must be rejected here.
   **Fix:** add `Catalogue.findBorrowable(catalogueNumber) : Borrowable`, which
   returns `null` for missing or reference-only items. Restart.

### Second pass

1. `Library.logIn(memberNumber)` → `Member`.
2. `Catalogue.findBorrowable(catalogueNumber)` → `Borrowable` (or `null`: the
   system reports that the item cannot be held, and the scenario ends).
3. `Member.placeHold(item)` delegates to `item.placeHold(member)`.
4. `BorrowableItem.placeHold` checks `isOnLoan()`, which is `borrower != null`.
   The item is on loan, so a hold is allowed. If it were not on loan, the member
   should just borrow it. It also checks that the member is not the current
   borrower.
5. `BorrowableItem` creates `new Hold(member, this, today)` and appends it to
   its `holds` list. The list is ordered, so holds are served first come, first
   served.
6. The `Hold` is returned to the member.
   **Gap:** the member has no way to see their own holds afterwards. A hold only
   lives in the item's list, so finding a member's holds would mean scanning
   every item in the catalogue.
   **Fix:** `Member` keeps `holds : List<Hold>` with `addHold(hold)` and
   `getHolds()`. `Member.placeHold` records the hold returned in step 6.
   Restart.

### Third pass

All steps go through without changes, so the design has **stabilized**:

`Library` (log in) → `Catalogue` (find a borrowable item) → `Member.placeHold`
→ `BorrowableItem.placeHold` (check on loan, create `Hold`, queue it) →
`Member.addHold` (remember it).

### Which class should know whether an item is currently on loan?

| Candidate | What it makes easy | What it makes awkward |
| --- | --- | --- |
| **`BorrowableItem`** (a `borrower` field) — *chosen* | `isOnLoan()` is a constant-time check on the object you already have. No extra class. | Loan details (due date, borrow date, history) do not fit well on the item. `Member` also needs to know what it borrowed, so the two references must be kept in sync. |
| **A separate `Loan` class** (member, item, due date), kept in a `LoanRegistry` owned by `Library` | One source of truth for loans. Due dates and late fees, which the spec mentions, have a natural home. Loan history comes for free. | Every on-loan check has to go through the registry, so the item cannot answer by itself. More classes and more collaboration. |
| **`Member`** (a list of borrowed items) | Easy to list what a member has borrowed. | Answering "is this item on loan?" needs a scan over every member. |

`BorrowableItem` is the simplest answer for this specification. Since the spec
already mentions late fees, a `Loan` class with a due date is the likely next
refactoring once fines have to be computed.

## Question 3: From a user story to a use case

> As a student, I want to reserve an available study room for a particular time
> so that my group has a place to meet.

**Use Case: Reserve a Study Room**

**Primary actor:** Student

**Preconditions:**

- The student is signed in.
- The student has selected a room, a date, and a time.

**Trigger:** The student asks the system to reserve the selected room for the
selected date and time.

**Success outcome:** A reservation for that room, date, and time is recorded
under the student's name. No other reservation for that room overlaps it. The
student has been shown a confirmation.

**Main success scenario:**

1. The student asks to reserve the selected room for the selected date and time.
2. The system checks that the room is still available at that time.
3. The system records the reservation for the student.
4. The system shows the student a confirmation with the room, date, and time.

**Extensions:**

- **2a.** The room is no longer available at that time, because someone else
  reserved it after the student selected it.
  1. The system tells the student that the room is no longer available at that
     time.
  2. The system records no reservation. The student may pick another room or
     time, which starts the use case again. The use case ends.
- **3a.** The system cannot record the reservation (for example, the booking
  service is unreachable).
  1. The system tells the student that the reservation was not made and that
     they may try again.
  2. The use case ends with no reservation recorded. The student observes an
     error message, and the system's state does not change.

**Review checklist:**

- *One user goal?* Yes: reserve one room for one time. Browsing rooms,
  cancelling, and managing all bookings are separate use cases.
- *Preconditions are facts?* Yes. Signing in and selecting the room are
  assumed to have already happened. They are not steps.
- *Each step is an actor action or an observable system responsibility?* Yes.
  Steps 1 and 4 are what the student does and sees; steps 2 and 3 are system
  responsibilities.
- *Failure paths separated from the success path?* Yes, as 2a and 3a, each tied
  to a step.
- *Testable success outcome?* Yes. After the use case, there is exactly one
  reservation for that room at that time, it belongs to the student, and a
  confirmation was shown.
- *No premature design?* No buttons, classes, methods, or database tables are
  named. Steps 2 and 3 must happen together, so that two students cannot both
  pass step 2 for the same slot. That is a requirement on the design; how it is
  done, such as a transaction, is left to the implementation.

**Scope check:** "Manage all of my room bookings" is an epic: it covers reserve,
view, change, and cancel. "Build the room-booking form" is an implementation
task: it names no user and no benefit. "Reserve an available study room" is one
focused, implementable goal, so it maps to one use case.
