# ExpenseFlow - V1 Requirements

## Goal

Help a user track money owed by friends, roommates, colleagues, and travel groups without requiring other members to create accounts.

---

## Actors

### Owner

The logged-in user.

Can:

* Create groups
* Add contacts
* Add expenses
* Record payments
* Generate share links
* View dashboard

### Contact

Non-logged-in participant.

Can:

* Open share link
* View group ledger
* View balances
* View payment history

Cannot:

* Edit expenses
* Delete expenses
* Modify balances

---

## Core Features

### Authentication

* Email/Password login
* Single owner account

### Contacts

Store:

* Name
* Phone Number (optional)
* Email (optional)

### Groups

Examples:

* Goa Trip
* Dinner Night
* Flat Expenses

### Expenses

Store:

* Title
* Amount
* Date
* Paid By
* Participants
* Split Information

### Payments

Store:

* Amount
* Date
* Contact
* Notes

### Ledger

Automatically calculate:

* Amount Owed
* Amount Paid
* Outstanding Balance

### Share Links

Public tokenized links.

Users can:

* View complete group ledger
* View balances
* View payment history

### Dashboard

Display:

* Total Outstanding
* People Who Owe Money
* Groups With Pending Payments

---

## AI Features

### AI Expense Parser

Example:

"Paid 2400 for dinner with Shri and Rexson"

### AI Payment Parser

Example:

"Shri gave me 500 today"

### Bill OCR

Upload receipt image.

Extract:

* Total Amount
* Items
* Taxes

---

## Out Of Scope

* Multi-user collaboration
* Real-time updates
* WhatsApp automation
* Agent workflows
* RAG chatbot
* UPI integration
