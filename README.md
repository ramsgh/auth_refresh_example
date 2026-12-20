# Authentication API

This project is a simple API for user registration and login, built using Node.js, Express, and MongoDB.

## Requirements

- Node.js and npm must be installed.
- MongoDB must be running locally, or you must have a MongoDB connection URI.

## Setup

1. Open a terminal in the project folder and install the dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root and add the values ​​below. Use your actual MongoDB URI and a long, random secret value. 

```env
MONGO_URI=mongodb://127.0.0.1:27018/authentication_bcrypt
PORT=5000
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
JWT_REFRESH_SECRET=replace_with_another_long_random_secret
JWT_REFRESH_EXPIRES_IN=2d
```

Do not commit the `.env` file to Git; it is already included in `.gitignore`.

3. Start the server:

```bash
npm run dev
```

Or, for a standard start:

```bash
npm start
```

Once the MongoDB connection is successful, the server will run at `http://localhost:5000`. If you prefer a different port, change the `PORT` value in the `.env` file.

## Testing in Postman

First, create a user by sending a `POST` request to `http://localhost:5000/api/auth/register`. Select **Body → raw → JSON** and provide the following:

```json
{
"name": "Test User",
"email": "test@example.com",
"password": "TestPass123"
}
```

Next, send a `POST` request to `http://localhost:5000/api/auth/login`. Provide the same email and password in the body:

```json
{
"email": "test@example.com",
"password": "TestPass123"
}
```

Upon a successful login, the response will include a JWT token and user details. The password will be saved in the database as a bcrypt hash.

## API routes

| Method | Endpoint | Function |
|---|---|---|
| `POST` | `/api/auth/register` | Creates a new user |
| `POST` | `/api/auth/login` | Verifies email/password and returns a JWT |
| `POST` | `/api/auth/refresh` | Refreshes the access token using the refresh token stored in a cookie |

If the email already exists, the registration endpoint will return a `409` status code. If the login details are incorrect, it will return a `401` status code.

## Common issues

- **MongoDB connection error:** Check if MongoDB is running and ensure the `MONGO_URI` in the `.env` file is correct.
- **Postman `404 Not Found`:** Verify that the URL path is `/api/auth/login` or `/api/auth/register`. There is no route named `/auth/loginUser` in this project.
- **Login `401`:** Ensure you are using the same email and password that were used during registration.
- **Login `500`:** Check if the `JWT_SECRET` and `JWT_EXPIRES_IN` values ​​are defined in the `.env` file.