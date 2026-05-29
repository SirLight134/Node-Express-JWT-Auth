# Node Express JWT Auth

A Node.js + Express authentication demo using JWT (JSON Web Tokens) with MongoDB. Users can sign up, log in, and access a protected smoothie recipes page.

## Features

- User signup and login with email/password
- Password hashing with bcrypt
- JWT-based authentication stored in HTTP-only cookies
- Protected routes via middleware (`requireAuth`, `checkUser`)
- Server-rendered views with EJS
- MongoDB integration via Mongoose

## Tech Stack

| Tool         | Version   |
|--------------|-----------|
| Express      | ^4.17.1   |
| Mongoose     | ^5.13.23  |
| jsonwebtoken | ^9.0.2    |
| bcrypt       | ^6.0.0    |
| cookie-parser| ^1.4.7    |
| EJS          | ^3.1.3    |
| validator    | ^13.15.15 |

## Prerequisites

- [Node.js](https://nodejs.org/) (v12+)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/iamshaunjp/node-express-jwt-auth.git
   cd node-express-jwt-auth
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up MongoDB — update the connection URI in `app.js` with your own MongoDB URI.

4. Start the server:
   ```bash
   node app.js
   ```
   > **Note:** `npm run start` and `npm run dev` currently reference `server.js` (which does not exist). Use `node app.js` directly, or update `package.json` scripts.

5. Open [http://localhost:3000](http://localhost:3000).

## Routes

| Route       | Method | Auth Required | Description            |
|-------------|--------|---------------|------------------------|
| `/`         | GET    | No            | Home page              |
| `/signup`   | GET    | No            | Signup form            |
| `/signup`   | POST   | No            | Create user account    |
| `/login`    | GET    | No            | Login form             |
| `/login`    | POST   | No            | Authenticate user      |
| `/logout`   | GET    | No            | Clear JWT cookie       |
| `/smoothies`| GET    | Yes           | Protected recipes page |

## Known Issues

- `npm start` / `npm run dev` scripts are broken — they reference `server.js` instead of `app.js`
- MongoDB URI and JWT secret are hardcoded — should use environment variables
- No global error handling middleware
- `swagger-ui-express` is listed as a dependency but never used

## License

ISC
