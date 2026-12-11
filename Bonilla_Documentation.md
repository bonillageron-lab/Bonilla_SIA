# Bonilla Movies REST API Documentation

SIA101 – Final Examination | Part B: GitHub Documentation and Project Submission

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technologies Used](#technologies-used)
3. [Project Structure](#project-structure)
4. [Installation and Setup](#installation-and-setup)
5. [Authentication](#authentication)
6. [API Endpoints](#api-endpoints)
7. [Sample Requests and Responses](#sample-requests-and-responses)
8. [HTTP Status Codes](#http-status-codes)
9. [Security and GitHub Submission](#security-and-github-submission)
10. [Known Issues](#known-issues)

## Project Overview

Bonilla_SIA_IM is an Express REST API for managing movies, actors, directors, genres, movie-actor associations, and reviews using Firebase Cloud Firestore. It supports CRUD operations through HTTP requests. Public read endpoints allow retrieval of records; write endpoints require Firebase Authentication and enforce record ownership.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime |
| Express ^5.3.0 | REST API routing and middleware |
| Firebase Admin SDK ^14.6.0 | Firestore access and token verification |
| Firebase Authentication | Email/password login and ID tokens |
| CORS ^2.8.6 | Cross-origin request handling |
| Postman | API client |
| GitHub | Source code repository |

## Project Structure

```text
Bonilla_SIA_IM/
├── configuration/
│   └── firebaseConfig.js
├── controllers/
│   ├── actorsControllers.js
│   ├── directorsController.js
│   ├── genresController.js
│   ├── movieActorCrontrollers.js
│   ├── movieController.js
│   └── reviewsControllers.js
├── credentials/
│   └── serviceAccountKey.json (local only)
├── middleware/
│   └── auth.js
├── routes/
│   ├── actorRoutes.js
│   ├── authRoutes.js
│   ├── directorRoutes.js
│   ├── genreRoutes.js
│   ├── movieActorRoutes.js
│   ├── movieRoutes.js
│   └── reviewRoutes.js
├── .env (local only)
├── package.json
├── package-lock.json
└── server.js
```

Controllers handle database operations, routes map HTTP methods to controllers, middleware verifies authentication, and configuration initializes Firebase. `server.js` loads environment variables and starts the API.

## Installation and Setup

1. Install a supported Node.js LTS release (Node.js 22 or newer recommended), npm, Git, VS Code and Postman.
2. Clone your GitHub repository and open the folder containing `package.json`.

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
npm install
```

3. Create or select a Firebase project. Enable Cloud Firestore and Email/Password authentication. Create a test user in Firebase Authentication.
4. Generate a service account private key in Firebase project settings and save it locally as `credentials/serviceAccountKey.json`. Never commit this file.
5. Create `.env` in the project root:

```dotenv
PORT=3000
FIREBASE_WEB_API_KEY=YOUR_FIREBASE_WEB_API_KEY
```

Optional variables: `GOOGLE_APPLICATION_CREDENTIALS` (absolute path to a service account JSON file) and `CLIENT_ORIGIN` (comma-separated allowed origins). The server loads `.env` itself; dotenv is not required. Use the same Firebase project for login and Admin SDK credentials.

6. Apply the authentication correction in [Known Issues](#known-issues) before testing protected routes.
7. Start the application:

```bash
npm start
```

Default base URL: `http://localhost:3000`. Check `GET /health` for database connectivity.

## Authentication

Send `POST /api/auth/login` with `Content-Type: application/json` and a registered Firebase user's email and password.

```json
{"email":"student@example.com","password":"YOUR_PASSWORD"}
```

Example successful response (200 OK; placeholders):

```json
{"message":"Login successful","uid":"FIREBASE_UID","email":"student@example.com","idToken":"FIREBASE_ID_TOKEN","refreshToken":"REFRESH_TOKEN","expiresIn":"3600"}
```

For POST, PUT, PATCH and DELETE resource requests, set Postman Authorization to Bearer Token and paste the `idToken`, not the refresh token. Login and GET endpoints do not require authentication.

```http
Authorization: Bearer FIREBASE_ID_TOKEN
Content-Type: application/json
```

The verified UID is assigned to `userId` on creation. Omit `userId` in request bodies unless it matches the signed-in user. Only the record owner may update or delete a record.

## API Endpoints

All paths below are relative to the base URL. `:id` is the record identifier.

| Method | Endpoint | Authentication | Purpose |
| --- | --- | --- | --- |
| GET | `/` | No | API status |
| GET | `/health` | No | Firestore connectivity |
| POST | `/api/auth/login` | No | Obtain Firebase ID token |
| GET | `/api/movies` | No | List records |
| GET | `/api/movies/:id` | No | Retrieve record |
| POST | `/api/movies` | Yes | Create record |
| PUT | `/api/movies/:id` | Yes | Update record |
| PATCH | `/api/movies/:id` | Yes | Update selected fields |
| DELETE | `/api/movies/:id` | Yes | Delete record |
| GET | `/api/actors` | No | List records |
| GET | `/api/actors/:id` | No | Retrieve record |
| POST | `/api/actors` | Yes | Create record |
| PUT | `/api/actors/:id` | Yes | Update record |
| PATCH | `/api/actors/:id` | Yes | Update selected fields |
| DELETE | `/api/actors/:id` | Yes | Delete record |
| GET | `/api/directors` | No | List records |
| GET | `/api/directors/:id` | No | Retrieve record |
| POST | `/api/directors` | Yes | Create record |
| PUT | `/api/directors/:id` | Yes | Update record |
| PATCH | `/api/directors/:id` | Yes | Update selected fields |
| DELETE | `/api/directors/:id` | Yes | Delete record |
| GET | `/api/genres` | No | List records |
| GET | `/api/genres/:id` | No | Retrieve record |
| POST | `/api/genres` | Yes | Create record |
| PUT | `/api/genres/:id` | Yes | Update record |
| PATCH | `/api/genres/:id` | Yes | Update selected fields |
| DELETE | `/api/genres/:id` | Yes | Delete record |
| GET | `/api/movie-actors` | No | List records |
| GET | `/api/movie-actors/:id` | No | Retrieve record |
| POST | `/api/movie-actors` | Yes | Create record |
| PUT | `/api/movie-actors/:id` | Yes | Update record |
| PATCH | `/api/movie-actors/:id` | Yes | Update selected fields |
| DELETE | `/api/movie-actors/:id` | Yes | Delete record |
| GET | `/api/reviews` | No | List records |
| GET | `/api/reviews/:id` | No | Retrieve record |
| POST | `/api/reviews` | Yes | Create record |
| PUT | `/api/reviews/:id` | Yes | Update record |
| PATCH | `/api/reviews/:id` | Yes | Update selected fields |
| DELETE | `/api/reviews/:id` | Yes | Delete record |

**Implementation note:** PUT and PATCH use the same merge-update controller; PUT does not replace the entire document. Movie-actor records use the Firestore document ID (e.g. `movieActor1`) in URLs; `movieActorId` stores the character name. No referential integrity or cascade deletion is implemented by these controllers.

## Sample Requests and Responses

The following are illustrative examples derived from the source code, not actual Postman test results. Replace sample IDs with existing records or IDs returned by POST. IDs are generated by the server and may differ.

`GET /` returns `{"message":"Castillo Movies API is running","status":"Online"}` in the supplied code. `GET /health` returns `{"status":"ok","database":"connected"}` when Firestore is reachable.

### Movies

**POST `/api/movies`** — request body:
```json
{
  "title": "Interstellar",
  "releaseYear": 2014,
  "description": "A journey beyond Earth.",
  "receivedOscar": true
}
```

Response (201 Created):
```json
{
  "message": "Movie created successfully",
  "movie": {
    "title": "Interstellar",
    "releaseYear": 2014,
    "description": "A journey beyond Earth.",
    "receivedOscar": true,
    "userId": "FIREBASE_UID",
    "id": "movie1",
    "movieId": "movie1"
  }
}
```

**GET `/api/movies`** — no body; response (200 OK):
```json
[
  {
    "title": "Interstellar",
    "releaseYear": 2014,
    "description": "A journey beyond Earth.",
    "receivedOscar": true,
    "userId": "FIREBASE_UID",
    "id": "movie1",
    "movieId": "movie1"
  }
]
```

**GET `/api/movies/movie1`** — no body; response (200 OK):
```json
{
  "title": "Interstellar",
  "releaseYear": 2014,
  "description": "A journey beyond Earth.",
  "receivedOscar": true,
  "userId": "FIREBASE_UID",
  "id": "movie1",
  "movieId": "movie1"
}
```

**PUT `/api/movies/movie1`** — example request:
```json
{
  "title": "Interstellar",
  "releaseYear": 2014,
  "description": "A journey beyond Earth.",
  "receivedOscar": true
}
```

**PATCH `/api/movies/movie1`** — example request:
```json
{
  "title": "Interstellar (2014)"
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "Movie updated successfully",
  "movie": {
    "title": "Interstellar (2014)",
    "releaseYear": 2014,
    "description": "A journey beyond Earth.",
    "receivedOscar": true,
    "userId": "FIREBASE_UID",
    "id": "movie1",
    "movieId": "movie1"
  }
}
```

**DELETE `/api/movies/movie1`** — no body; response (200 OK):
```json
{
  "message": "Movie deleted successfully",
  "movie": {
    "title": "Interstellar (2014)",
    "releaseYear": 2014,
    "description": "A journey beyond Earth.",
    "receivedOscar": true,
    "userId": "FIREBASE_UID",
    "id": "movie1",
    "movieId": "movie1"
  }
}
```

### Actors

**POST `/api/actors`** — request body:
```json
{
  "firstName": "Matthew",
  "lastName": "McConaughey"
}
```

Response (201 Created):
```json
{
  "message": "actors record created successfully",
  "data": {
    "firstName": "Matthew",
    "lastName": "McConaughey",
    "userId": "FIREBASE_UID",
    "id": "actor1",
    "actorId": "actor1",
    "actorName": "Matthew McConaughey"
  }
}
```

**GET `/api/actors`** — no body; response (200 OK):
```json
[
  {
    "firstName": "Matthew",
    "lastName": "McConaughey",
    "userId": "FIREBASE_UID",
    "id": "actor1",
    "actorId": "actor1",
    "actorName": "Matthew McConaughey"
  }
]
```

**GET `/api/actors/actor1`** — no body; response (200 OK):
```json
{
  "firstName": "Matthew",
  "lastName": "McConaughey",
  "userId": "FIREBASE_UID",
  "id": "actor1",
  "actorId": "actor1",
  "actorName": "Matthew McConaughey"
}
```

**PUT `/api/actors/actor1`** — example request:
```json
{
  "firstName": "Matthew",
  "lastName": "McConaughey"
}
```

**PATCH `/api/actors/actor1`** — example request:
```json
{
  "firstName": "Matthew",
  "lastName": "McConaughey"
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "actors record updated successfully",
  "data": {
    "firstName": "Matthew",
    "lastName": "McConaughey",
    "userId": "FIREBASE_UID",
    "id": "actor1",
    "actorId": "actor1",
    "actorName": "Matthew McConaughey"
  }
}
```

**DELETE `/api/actors/actor1`** — no body; response (200 OK):
```json
{
  "message": "actors record deleted successfully",
  "id": "actor1"
}
```

### Directors

**POST `/api/directors`** — request body:
```json
{
  "firstName": "Christopher",
  "lastName": "Nolan"
}
```

Response (201 Created):
```json
{
  "message": "directors record created successfully",
  "data": {
    "firstName": "Christopher",
    "lastName": "Nolan",
    "userId": "FIREBASE_UID",
    "id": "director1",
    "directorId": "director1",
    "directorName": "Christopher Nolan"
  }
}
```

**GET `/api/directors`** — no body; response (200 OK):
```json
[
  {
    "firstName": "Christopher",
    "lastName": "Nolan",
    "userId": "FIREBASE_UID",
    "id": "director1",
    "directorId": "director1",
    "directorName": "Christopher Nolan"
  }
]
```

**GET `/api/directors/director1`** — no body; response (200 OK):
```json
{
  "firstName": "Christopher",
  "lastName": "Nolan",
  "userId": "FIREBASE_UID",
  "id": "director1",
  "directorId": "director1",
  "directorName": "Christopher Nolan"
}
```

**PUT `/api/directors/director1`** — example request:
```json
{
  "firstName": "Christopher",
  "lastName": "Nolan"
}
```

**PATCH `/api/directors/director1`** — example request:
```json
{
  "firstName": "Christopher",
  "lastName": "Nolan"
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "directors record updated successfully",
  "data": {
    "firstName": "Christopher",
    "lastName": "Nolan",
    "userId": "FIREBASE_UID",
    "id": "director1",
    "directorId": "director1",
    "directorName": "Christopher Nolan"
  }
}
```

**DELETE `/api/directors/director1`** — no body; response (200 OK):
```json
{
  "message": "directors record deleted successfully",
  "id": "director1"
}
```

### Genres

**POST `/api/genres`** — request body:
```json
{
  "genreName": "Science Fiction",
  "description": "Stories about science and technology."
}
```

Response (201 Created):
```json
{
  "message": "genres record created successfully",
  "data": {
    "genreName": "Science Fiction",
    "description": "Stories about science and technology.",
    "userId": "FIREBASE_UID",
    "id": "genre1",
    "genreId": "genre1"
  }
}
```

**GET `/api/genres`** — no body; response (200 OK):
```json
[
  {
    "genreName": "Science Fiction",
    "description": "Stories about science and technology.",
    "userId": "FIREBASE_UID",
    "id": "genre1",
    "genreId": "genre1"
  }
]
```

**GET `/api/genres/genre1`** — no body; response (200 OK):
```json
{
  "genreName": "Science Fiction",
  "description": "Stories about science and technology.",
  "userId": "FIREBASE_UID",
  "id": "genre1",
  "genreId": "genre1"
}
```

**PUT `/api/genres/genre1`** — example request:
```json
{
  "genreName": "Science Fiction",
  "description": "Stories about science and technology."
}
```

**PATCH `/api/genres/genre1`** — example request:
```json
{
  "description": "Speculative science and technology."
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "genres record updated successfully",
  "data": {
    "genreName": "Science Fiction",
    "description": "Speculative science and technology.",
    "userId": "FIREBASE_UID",
    "id": "genre1",
    "genreId": "genre1"
  }
}
```

**DELETE `/api/genres/genre1`** — no body; response (200 OK):
```json
{
  "message": "genres record deleted successfully",
  "id": "genre1"
}
```

### Movie Actors

**POST `/api/movie-actors`** — request body:
```json
{
  "movieId": "movie1",
  "actorId": "actor1",
  "movieActorId": "Cooper"
}
```

Response (201 Created):
```json
{
  "message": "movieActors record created successfully",
  "data": {
    "movieId": "movie1",
    "actorId": "actor1",
    "movieActorId": "Cooper",
    "userId": "FIREBASE_UID",
    "id": "movieActor1"
  }
}
```

**GET `/api/movie-actors`** — no body; response (200 OK):
```json
[
  {
    "movieId": "movie1",
    "actorId": "actor1",
    "movieActorId": "Cooper",
    "userId": "FIREBASE_UID",
    "id": "movieActor1"
  }
]
```

**GET `/api/movie-actors/movieActor1`** — no body; response (200 OK):
```json
{
  "movieId": "movie1",
  "actorId": "actor1",
  "movieActorId": "Cooper",
  "userId": "FIREBASE_UID",
  "id": "movieActor1"
}
```

**PUT `/api/movie-actors/movieActor1`** — example request:
```json
{
  "movieId": "movie1",
  "actorId": "actor1",
  "movieActorId": "Cooper"
}
```

**PATCH `/api/movie-actors/movieActor1`** — example request:
```json
{
  "movieActorId": "Joseph Cooper"
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "movieActors record updated successfully",
  "data": {
    "movieId": "movie1",
    "actorId": "actor1",
    "movieActorId": "Joseph Cooper",
    "userId": "FIREBASE_UID",
    "id": "movieActor1"
  }
}
```

**DELETE `/api/movie-actors/movieActor1`** — no body; response (200 OK):
```json
{
  "message": "movieActors record deleted successfully",
  "id": "movieActor1"
}
```

### Reviews

**POST `/api/reviews`** — request body:
```json
{
  "movieId": "movie1",
  "reviewerName": "Alex",
  "comment": "Excellent film.",
  "rating": 9
}
```

Response (201 Created):
```json
{
  "message": "reviews record created successfully",
  "data": {
    "movieId": "movie1",
    "reviewerName": "Alex",
    "comment": "Excellent film.",
    "rating": 9,
    "userId": "FIREBASE_UID",
    "id": "review1",
    "reviewId": "review1"
  }
}
```

**GET `/api/reviews`** — no body; response (200 OK):
```json
[
  {
    "movieId": "movie1",
    "reviewerName": "Alex",
    "comment": "Excellent film.",
    "rating": 9,
    "userId": "FIREBASE_UID",
    "id": "review1",
    "reviewId": "review1"
  }
]
```

**GET `/api/reviews/review1`** — no body; response (200 OK):
```json
{
  "movieId": "movie1",
  "reviewerName": "Alex",
  "comment": "Excellent film.",
  "rating": 9,
  "userId": "FIREBASE_UID",
  "id": "review1",
  "reviewId": "review1"
}
```

**PUT `/api/reviews/review1`** — example request:
```json
{
  "movieId": "movie1",
  "reviewerName": "Alex",
  "comment": "Excellent film.",
  "rating": 9
}
```

**PATCH `/api/reviews/review1`** — example request:
```json
{
  "rating": 10
}
```

Both update methods return 200 OK with the following format (PATCH example):
```json
{
  "message": "reviews record updated successfully",
  "data": {
    "movieId": "movie1",
    "reviewerName": "Alex",
    "comment": "Excellent film.",
    "rating": 10,
    "userId": "FIREBASE_UID",
    "id": "review1",
    "reviewId": "review1"
  }
}
```

**DELETE `/api/reviews/review1`** — no body; response (200 OK):
```json
{
  "message": "reviews record deleted successfully",
  "id": "review1"
}
```

### Validation Rules

| Resource | Creation requirements |
| --- | --- |
| Movies | Nonempty title and integer releaseYear of at least 1888; releaseDate is accepted as an alias. |
| Actors / Directors | firstName and lastName; both must be supplied when updating either name. |
| Genres | Nonempty genreName and description. |
| Movie Actors | movieId, actorId and movieActorId (characterName accepted on creation). |
| Reviews | movieId, reviewerName, comment and numeric rating from 0 to 10. |

## HTTP Status Codes

| Code | Meaning |
| --- | --- |
| 200 | Successful read, login, update or deletion |
| 201 | Record created |
| 400 | Invalid request or validation failure |
| 401 | Missing/invalid token or failed login |
| 403 | Ownership violation |
| 404 | Record not found |
| 429 | Too many login attempts |
| 500 | Internal server error |
| 502 | Firebase Authentication unreachable |
| 503 | Database unavailable or login not configured |

Example missing-token response (401):

```json
{"message":"Access denied. No token provided."}
```

Example invalid-token response (401):

```json
{"message":"Invalid or expired token."}
```

## Security and GitHub Submission

Create `.gitignore` before staging files:

```gitignore
node_modules/
.env
.env.*
!.env.example
credentials/
serviceAccountKey.json
*.log
```

The supplied archive contains `.env` and a service account JSON file. Keep both local. If a private key was exposed or committed, revoke it and generate a new one; removing the file from the latest commit alone does not remove it from Git history.

Save this documentation as `Bonilla_Documentation.md`. Also copy its contents to `README.md` in the repository root to satisfy the explicit README requirement and display the documentation on GitHub.

Create a GitHub repository, then run the following in the project folder for a new local repository:

```bash
git init
git add .
git status
git diff --cached --name-only
```

Verify no credentials or `.env` files are staged before proceeding:

```bash
git commit -m "Add Movies REST API and documentation"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

If a repository already exists, use its existing remote rather than adding another one.

**Repository link for submission:** `https://github.com/YOUR_USERNAME/YOUR_REPOSITORY` (replace with your actual link).

### Part B Submission Checklist

- [ ] Complete Express REST API source uploaded to GitHub (5 points).
- [ ] README.md includes overview, technologies and structure (5 points).
- [ ] Installation, dependencies, environment and setup documented (5 points).
- [ ] All endpoints, HTTP methods, authentication and sample requests/responses documented (10 points).
- [ ] Credentials excluded and actual GitHub link submitted (5 points).

## Known Issues

The supplied `middleware/auth.js` imports `getAuth` from `firebaseConfig.js`, but that module exports `auth`, not `getAuth`. This causes token verification to fail even for valid tokens. Recommended correction in `middleware/auth.js`:

```js
const { auth } = require("../configuration/firebaseConfig");
```

Replace `await getAuth().verifyIdToken(token)` with:

```js
const decodedToken = await auth.verifyIdToken(token);
```

The supplied server also uses the label “Castillo Movies API” in its status response and console log. Rename those strings to “Bonilla Movies API” if desired; the examples above preserve the current source behavior.

This documentation is based on static inspection of the uploaded project. The source code has not been modified, live Firebase requests have not been executed, and no GitHub repository has been created or verified.
