# StockTastic System

StockTastic is a web-based inventory, menu reservation, and loyalty system built with React (Vite), Tailwind CSS, and Firebase (Authentication + Firestore). It supports three roles: **customer**, **cashier**, and **admin**.

Customers browse the menu, reserve items, collect loyalty points, and manage their reservations. Cashiers handle reservations, process orders from a cart, and track customer points. Admins manage menu items and customers. The project does not include seeded accounts or Firestore data.

## Tech stack

- React + Vite
- Tailwind CSS + Lucide icons
- Firebase Authentication (email/password) and Firestore
- Toast notifications

## Getting started

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Open the Vite URL printed in the terminal (usually `http://localhost:5173`).

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build production files into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Firebase configuration

Firebase is initialized directly in [`src/firebase.js`](src/firebase.js) with the client config for the `smart-loyalty-4ed01` project. To use your own Firebase project, replace that config with the values from **Firebase Console -> Project settings -> Your apps**, and make sure **Authentication -> Sign-in method -> Email/Password** is enabled and **Firestore Database** is created.

This configuration uses a Firebase web API key, which is a public client identifier; security depends on your Firebase Authentication settings and Firestore Security Rules. The repository does not include a Firestore rules file, so add and deploy rules in Firebase before using this outside a classroom demo.

## Accounts and demo login

There are **no seeded demo accounts**. Create your own accounts as follows.

### Customer accounts

Use **Create Account** on the landing page (or the **Create Account** menu item) and enter:

- Email
- Username
- Password (at least 6 characters)

Submitting creates a Firebase Auth user and a Firestore document at `users/{uid}` with:

```json
{
  "role": "customer",
  "name": "<username>",
  "email": "<email>",
  "points": 0,
  "createdAt": "<server timestamp>"
}
```

Auth persistence is set to `browserSessionPersistence`, so a signed-in session lasts for the browser session and ends when the browser session closes.

### Customer, Cashier, and Admin sign-in

The footer has **Customer**, **Cashier**, and **Admin** links that open the sign-in form for that role. Sign-in checks the required role against the `role` field in `users/{uid}` in Firestore (case-insensitive; defaults to `customer` if the field is missing). The customer login form also has a **Forgot password?** option that sends a Firebase password reset email.

### Creating cashier and admin accounts

Cashier and admin accounts are not created through the UI. After creating an account normally, open **Firebase Console -> Firestore Database -> `users` -> `{uid}`** and set:

- `role`: `"cashier"` or `"admin"` (use the exact lowercase value)
- `name`, `email`, `points` (keep them present; `points` can start at `0`)

The dashboard switch in `src/App.jsx` expects the exact lowercase strings `"admin"` and `"cashier"`. Registration always creates a `customer` account, so roles must be assigned in Firestore. If you create the Auth user directly in the Firebase Console instead, also create the matching `users/{uid}` document with those fields.

## Firestore collections

- `users` - user profile, `role`, `name`, `email`, `points`
- `menuItems` - menu items with name, price, and stock
- `reservations` - customer reservations and their status (Pending / Completed / Cancelled)

No seed data or index setup is included; add menu items from the admin dashboard and create reservations from a customer account.

## Using the app

### Customer dashboard

- View **Today's Menu** and item availability.
- Make a reservation for a menu item; reservations earn loyalty points.
- View **My Reservations** grouped into **Pending**, **Completed**, and **Cancelled**, and cancel pending reservations.
- Open **Account Settings** to change the username or password (password changes require the current password).

### Cashier dashboard

- View and filter reservations by status (Pending / Completed / Cancelled) and search customers.
- Complete or cancel pending reservations.
- Search customers and view their points.
- Add menu items to the cart, review **Total** and points to earn, enter customer name, and check out to process the order. Checkout updates stock and awards loyalty points.

### Admin dashboard

- Manage the menu: add items with name, stock, and price; update stock or price; delete items.
- Manage customers: search by username, sort (name ascending/descending, points low/high), and filter by minimum points.

## Limitations

- This is a classroom/demo project: role enforcement is done in React, and no Firestore Security Rules are included. Lock down `users`, `menuItems`, and `reservations` in Firebase rules before any real use.
- Cashier and admin roles must be assigned manually in Firestore.
- The page title in `index.html` is still the default project name (`infomanagement-finals`).
