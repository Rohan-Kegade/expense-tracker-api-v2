# Expense Tracker API

The backend for a personal expense tracker. A REST API where each user signs up, logs expenses, organises them into categories, and sets a monthly budget per category.

The React frontend is in [expense-tracker-client-v2](https://github.com/Rohan-Kegade/expense-tracker-client-v2).

## Features

- **Accounts**: signup and login with hashed passwords (bcrypt) and JWT tokens.
- **Expenses**: create, list, update and delete expenses (amount, category, description, date).
- **Categories**: add and remove your own categories.
- **Budgets**: set, change and remove a budget per category.
- **Private data**: every record belongs to the logged-in user and every route except signup and login requires a valid token.
- **Profile**: update your name or email, or delete your account.

## Endpoints

All routes are under `/api`. Send the token as `Authorization: Bearer <token>`.

| Route | Auth | Purpose |
|---|---|---|
| `POST /auth/signup`, `/auth/login`, `/auth/logout` | no | Create an account, log in, log out |
| `PUT /users/update`, `DELETE /users/delete` | yes | Update or delete your account |
| `GET /expenses`, `POST /expenses` | yes | List or add expenses |
| `PUT /expenses/:id`, `DELETE /expenses/:id` | yes | Edit or remove an expense |
| `GET /categories`, `POST /categories`, `DELETE /categories/:name` | yes | Manage categories |
| `GET /budgets`, `POST /budgets`, `DELETE /budgets/:category` | yes | List, set (create or update) and remove budgets |

## Quick start

You need Node.js 20+ and a MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas)).

```bash
npm install
cp .envsample .env       # then fill in your values
npm run dev              # http://localhost:5000
```

To run a production build: `npm run build`, then `npm start`.

## Configuration

| Variable | What it does |
|---|---|
| `PORT` | Port to listen on (default `5000`) |
| `MONGO_URI` | MongoDB connection string. Data is stored in the `expense_tracker` database |
| `JWT_SECRET` | Long random string used to sign tokens |

## Tech stack

Node.js · Express 5 · TypeScript · MongoDB with Mongoose · JWT · bcrypt

## Project structure

```
src/
├── server.ts       app setup and route mounting
├── routes/         one file per resource
├── controllers/    request handling
├── services/       database logic
├── models/         Mongoose schemas: user, expense, category, budget
├── middleware/     JWT auth check
└── config/         database connection
```

## Limitations

- Tokens do not expire yet, and there is no refresh flow.
- Request fields (amount, dates, category names) are not validated for type or range yet.
- No automated tests yet.
- Meant for local use. Not deployed.
