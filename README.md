# Bankist — Modern Banking Application

Bankist is a feature-rich front-end banking application built with HTML, CSS, and modern JavaScript (ES6+).  

It simulates a real-world banking experience, allowing users to manage their finances through a clean, responsive, and interactive interface.

---

## Overview

Bankist is a fully data-driven application that demonstrates advanced DOM manipulation, complex data transformations, and structured application logic using modern JavaScript.

The project focuses on:

- Application state management
- Functional programming with array methods
- Clean UI rendering based on dynamic data
- Real-world financial operation simulation

---

## Key Features

### Secure Login Simulation
- Users log in with a username and PIN
- Each account has personalized transaction data
- UI updates dynamically after successful authentication

### Real-Time Financial Dashboard
Displays:

- Current balance
- Transaction history (deposits and withdrawals)
- Total income
- Total expenses
- Calculated interest

### Core Banking Operations

- **Money Transfers**  
  Transfer funds between accounts with validation checks.

- **Loan Requests**  
  Loans are approved if at least one previous deposit is ≥ 10% of the requested amount.

- **Account Closure**  
  Users can securely close their account, removing it from application state.

### Interactive UI Features

- Sort transactions by amount
- Automatic logout timer for enhanced security
- Smooth UI updates based on state changes

---

## Architecture & Implementation

The application follows a structured approach separating:

- Data
- UI rendering
- Application logic

All UI updates are derived directly from account state, ensuring consistency and maintainability.

---

## Technical Concepts Demonstrated

### Advanced Array Methods

High-order functions are used extensively:

- `map()`
- `filter()`
- `reduce()`
- `find()`
- `findIndex()`
- `some()`
- `every()`
- `sort()`

Used for:

- Calculating balances
- Summarizing income and expenses
- Validating loan eligibility
- Authenticating users
- Managing accounts

---

### Data Transformation

#### Username Generation

Usernames are automatically generated using method chaining:

```js
owner
  .toLowerCase()
  .split(' ')
  .map(name => name[0])
  .join('');
```

Example:  
`"Jonas Schmedtmann"` → `"js"`

#### Sorting Without Mutating Original Data

Transactions are sorted dynamically without modifying the original movements array.

---

### DOM Manipulation

The UI is rendered dynamically using:

```js
insertAdjacentHTML()
```

Features include:

- Building transaction rows dynamically
- Updating balances in real time
- Controlling UI visibility using CSS state changes
- Clearing and blurring input fields after submission

Event handling includes:

```js
e.preventDefault()
```

to control form behavior and improve UX.

---

### Modern JavaScript Features

- Optional Chaining (`?.`) for safe property access
- Template Literals for dynamic HTML generation
- Arrow Functions
- Method chaining
- Destructuring
- Clean separation of concerns

---

## Application Flow

1. User logs in
2. Dashboard renders account data
3. User performs operations (transfer, loan, sort, close account)
4. UI updates immediately based on new state
5. Auto logout triggers after inactivity

---

## Technologies Used

- HTML5
- CSS3 (Flexbox & Grid)
- JavaScript (ES6+)

---

## How to Run the Project

1. Clone the repository:

```bash
git clone <your-repo-url>
```

2. Open `index.html` in your browser.

No build tools or dependencies required.

---

## Project Purpose

Bankist demonstrates mastery of:

- Complex data manipulation
- Functional programming patterns
- Real-time UI rendering
- Structured application logic
- Modern JavaScript best practices

This project highlights strong proficiency in building interactive, data-driven frontend applications without relying on external frameworks.
