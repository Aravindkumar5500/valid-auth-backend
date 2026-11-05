# Authentication API — Node.js and Express

A backend authentication learning project using Express, MongoDB, bcrypt password hashing, JSON Web Tokens, and email-based OTP password reset.

## Features in the current code

- User registration with bcrypt password hashing
- Login with bcrypt password comparison
- JWT generation and bearer-token verification middleware
- Email OTP generation for password reset
- OTP expiry handling and password update
- MongoDB persistence with Mongoose

## Tech stack

- Node.js
- Express
- MongoDB and Mongoose
- bcryptjs
- JSON Web Tokens
- Nodemailer
- dotenv

## Local setup

```bash
git clone https://github.com/Aravindkumar5500/valid-auth-backend.git
cd valid-auth-backend
npm install
cp .env.example .env
```

Fill in the local environment file:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
EMAIL_USER=your_sender_email
EMAIL_PASS=your_email_app_password
PORT=3005
```

Start the server:

```bash
npm start
```

## Security notes

This is a learning project, not a production-ready identity service. Before real-world use, review rate limiting and abuse protection for OTP endpoints, generic authentication errors, token lifecycle/revocation, email delivery security, validation, CORS policy, and data exposure in API responses. Use unique secrets and keep `.env` out of Git.

## Related repositories

There is also an older, near-duplicate repository named [Login-Auth-Backend](https://github.com/Aravindkumar5500/Login-Auth-Backend). This repository is the smaller one to keep as the primary auth example; avoid maintaining two copies of the same implementation.
