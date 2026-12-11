# Bonilla SIA IM – Movie Management API

## 1. Project Overview

Bonilla SIA IM is a backend REST API for a movie information and management system. It is built with **Node.js**, **Express**, and **Firebase Admin SDK**. The project uses **Cloud Firestore** to store movie-related records and **Firebase Authentication** to verify users.

The API supports viewing movie information and managing movies, genres, actors, directors, movie–actor records, and reviews. Creating, updating, and deleting records requires a valid Firebase ID token.

> **Project scope:** The ZIP file contains the backend/API project. It does not include a separate frontend application in the project files reviewed for this documentation.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime used to run the backend |
| Express 5 | Creates the web server and API routes |
| Firebase Admin SDK | Connects the server to Firebase services |
| Cloud Firestore | Stores the application's records |
| Firebase Authentication | Handles email/password sign-in and verifies ID tokens |
| CORS | Allows requests from configured client origins |

## 3. Project Structure

```text
Bonilla_SIA_IM/
└── Bonilla_SIA_IM/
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
    │   └── serviceAccountKey.json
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
    ├── .env
    ├── package.json
    └── server.js
```

### Main folders and files

- **configuration/firebaseConfig.js** – Initializes Firebase Admin and exports the Firestore database and Firebase Authentication services.
- **controllers/** – Contains the functions that process API requests, validate data, and perform Firestore operations.
- **routes/** – Defines the API URLs and connects each URL to its controller.
- **middleware/auth.js** – Checks the Firebase ID token before allowing protected operations.
- **credentials/serviceAccountKey.json** – Firebase service-account credentials used by the backend.
- **server.js** – Loads environment variables, configures Express, registers routes, and starts the server.
- **package.json** – Lists the Node.js dependencies and start command.

## 4. Installation and Setup

### Requirements

- Node.js and npm
- A Firebase project
- Cloud Firestore enabled in Firebase
- Firebase Authentication with the Email/Password sign-in provider enabled
- A Firebase service-account key for the backend

### Steps

1. Extract the project ZIP file.
2. Open the inner `Bonilla_SIA_IM` folder in Visual Studio Code or another code editor.
3. Open a terminal in that folder.
4. Install the dependencies:

   ```bash
   npm install
   ```

5. Configure the environment variables in `.env`:

   ```env
   FIREBASE_WEB_API_KEY=your_firebase_web_api_key
   PORT=3000
   ```

6. Place the Firebase service-account JSON file in the `credentials` folder, or set `GOOGLE_APPLICATION_CREDENTIALS` to its path.
7. Start the API:

   ```bash
   npm start
   ```

8. The server should run at:

   ```text
   http://localhost:3000
   ```

### Firebase configuration

The Firebase configuration file initializes the Admin SDK using the service-account credentials. It then creates the Firestore and Authentication service references used by the controllers and authentication middleware.

The backend looks for the service-account file at `credentials/serviceAccountKey.json` by default. It can use another path through the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.

**Important security note:** The supplied ZIP contains both a `.env` file and a Firebase service-account JSON file. Do not publish or share these files. Keep them out of GitHub and other public locations. If the credentials have already been exposed, ask the Firebase project administrator to rotate/revoke the exposed service-account key and review the API key restrictions. Use placeholder values in shared documentation.

## 5. Starting and Checking the Server

The server uses port `3000` by default. The `PORT` environment variable can change this.

### Root endpoint

```http
GET /
```

Returns a message indicating that the API is running.

Example response:

```json
{
  "message": "Castillo Movies API is running",
  "status": "Online"
}
```

### Health endpoint

```http
GET /health
```

Checks whether the server can access Firestore.

Example successful response:

```json
{
  "status": "ok",
  "database": "connected"
}
```

If Firestore cannot be reached, the endpoint returns HTTP `503`.

## 6. Authentication

The API uses Firebase Authentication. The login endpoint accepts an email and password and sends the sign-in request to Firebase Authentication.

### Login

```http
POST /api/auth/login
Content-Type: application/json
```

Request body:

```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

A successful response includes the user's UID, email, Firebase ID token, refresh token, and token expiration information.

The API requires `FIREBASE_WEB_API_KEY` to be configured. If it is missing, the login endpoint returns HTTP `503`.

### Using the access token

For protected requests, include the Firebase ID token in the `Authorization` header:

```http
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
```

The `verifyUser` middleware checks the token with Firebase Admin. If the token is missing, invalid, or expired, the request is rejected with HTTP `401`.

### Access rules

| Operation | Authentication |
|---|---|
| Get all records | Not required |
| Get one record | Not required |
| Create a record | Required |
| Update a record | Required |
| Delete a record | Required |

For the collections that use ownership checks, the signed-in user's UID is saved as `userId`. Only the user who owns a record can update or delete it. A submitted `userId`, if provided during creation, must match the authenticated user's UID.

## 7. API Endpoints

The API base URL for local development is:

```text
http://localhost:3000
```

All request bodies should use JSON. The route parameter `:id` represents the Firestore document ID or, where supported, the matching custom ID field.

### 7.1 Movies

Base route: `/api/movies`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/movies` | Get all movies | No |
| GET | `/api/movies/:id` | Get a movie by document ID or `movieId` | No |
| POST | `/api/movies` | Add a movie | Yes |
| PUT | `/api/movies/:id` | Update a movie | Yes |
| PATCH | `/api/movies/:id` | Partially update a movie | Yes |
| DELETE | `/api/movies/:id` | Delete a movie | Yes |

Movie creation requires a non-empty `title` and a valid `releaseYear` (the controller also accepts `releaseDate` as an alternative input). The year must be an integer of at least 1888.

Example create request:

```json
{
  "title": "Sample Movie",
  "description": "A short movie description.",
  "releaseYear": 2024,
  "receivedOscar": false
}
```

The server assigns a `movieId` such as `movie1` and sets `userId` from the verified Firebase token. The `receivedOscar` field can also be supplied as `gotOscar`.

### 7.2 Genres

Base route: `/api/genres`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/genres` | Get all genres | No |
| GET | `/api/genres/:id` | Get one genre | No |
| POST | `/api/genres` | Add a genre | Yes |
| PUT | `/api/genres/:id` | Update a genre | Yes |
| PATCH | `/api/genres/:id` | Partially update a genre | Yes |
| DELETE | `/api/genres/:id` | Delete a genre | Yes |

Required fields when creating a genre:

- `genreName`
- `description`

Both fields must contain non-empty text. The controller assigns an ID such as `genre1` and stores it in `genreId`.

### 7.3 Actors

Base route: `/api/actors`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/actors` | Get all actors | No |
| GET | `/api/actors/:id` | Get one actor | No |
| POST | `/api/actors` | Add an actor | Yes |
| PUT | `/api/actors/:id` | Update an actor | Yes |
| PATCH | `/api/actors/:id` | Partially update an actor | Yes |
| DELETE | `/api/actors/:id` | Delete an actor | Yes |

Required fields when creating an actor:

- `firstName`
- `lastName`

The controller trims the names and generates `actorName` by combining the first and last names. It assigns an ID such as `actor1` and stores it in `actorId`.

### 7.4 Directors

Base route: `/api/directors`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/directors` | Get all directors | No |
| GET | `/api/directors/:id` | Get one director | No |
| POST | `/api/directors` | Add a director | Yes |
| PUT | `/api/directors/:id` | Update a director | Yes |
| PATCH | `/api/directors/:id` | Partially update a director | Yes |
| DELETE | `/api/directors/:id` | Delete a director | Yes |

Required fields when creating a director:

- `firstName`
- `lastName`

The controller generates `directorName` from the two name fields and assigns an ID such as `director1`, stored in `directorId`.

### 7.5 Movie Actors

Base route: `/api/movie-actors`

This collection connects an actor to a movie and stores the character name associated with that movie.

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/movie-actors` | Get all movie–actor records | No |
| GET | `/api/movie-actors/:id` | Get one movie–actor record | No |
| POST | `/api/movie-actors` | Add a movie–actor record | Yes |
| PUT | `/api/movie-actors/:id` | Update a movie–actor record | Yes |
| PATCH | `/api/movie-actors/:id` | Partially update a movie–actor record | Yes |
| DELETE | `/api/movie-actors/:id` | Delete a movie–actor record | Yes |

Required fields when creating a record:

- `movieId`
- `actorId`
- `movieActorId` (used as the character name)

The controller also accepts `characterName` as an alternative input for `movieActorId`. The movie–actor document ID is generated using a value such as `movieActor1`.

### 7.6 Reviews

Base route: `/api/reviews`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/reviews` | Get all reviews | No |
| GET | `/api/reviews/:id` | Get one review | No |
| POST | `/api/reviews` | Add a review | Yes |
| PUT | `/api/reviews/:id` | Update a review | Yes |
| PATCH | `/api/reviews/:id` | Partially update a review | Yes |
| DELETE | `/api/reviews/:id` | Delete a review | Yes |

Required fields when creating a review:

- `movieId`
- `reviewerName`
- `comment`
- `rating`

The rating must be a number from `0` to `10`. The controller assigns an ID such as `review1` and stores it in `reviewId`.

Example create request:

```json
{
  "movieId": "movie1",
  "reviewerName": "Alex",
  "comment": "I enjoyed watching this movie.",
  "rating": 9
}
```

## 8. General CRUD Process

The controllers follow a common CRUD process:

1. **Create** – Receive JSON data, validate required fields, assign the authenticated user's UID, generate an ID, and save the document in Firestore.
2. **Read** – Retrieve all documents or find one document by its ID.
3. **Update** – Find the existing document, check ownership, validate the submitted changes, and save the changes.
4. **Delete** – Find the document, check ownership, and remove it from Firestore.

Most collections have their own controller file. The movie controller has its own movie-specific implementation.

## 9. HTTP Status Codes and Error Responses

| Status code | Meaning |
|---|---|
| `200 OK` | Request completed successfully |
| `201 Created` | A new record was created |
| `400 Bad Request` | Required data is missing or invalid |
| `401 Unauthorized` | Authentication token is missing, invalid, or expired |
| `403 Forbidden` | The user is not allowed to perform the requested action |
| `404 Not Found` | The requested record does not exist |
| `429 Too Many Requests` | Firebase sign-in has been temporarily rate-limited |
| `500 Internal Server Error` | An unexpected server error occurred |
| `502 Bad Gateway` | The API could not contact Firebase Authentication |
| `503 Service Unavailable` | A required service or configuration is unavailable |

The server has a general error handler that logs unexpected errors and returns a generic HTTP `500` response.

## 10. Testing the API

You can test the endpoints using Postman, Thunder Client, or another API testing tool.

Suggested testing order:

1. Run the server with `npm start`.
2. Open `GET http://localhost:3000/` to check whether the API is running.
3. Open `GET http://localhost:3000/health` to check the Firestore connection.
4. Sign in using `POST http://localhost:3000/api/auth/login`.
5. Copy the returned `idToken`.
6. Add the token as a Bearer token when testing POST, PUT, PATCH, and DELETE requests.
7. Test the GET endpoints to view the saved records.
8. Test update and delete operations using records owned by the signed-in user.

Example protected request headers:

```http
Content-Type: application/json
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
```

## 11. Notes and Limitations

- The API uses Firestore collections rather than a relational SQL database.
- GET endpoints are public in the current route configuration. They do not require a Firebase token.
- Write operations are protected by Firebase token verification.
- Ownership checks prevent users from updating or deleting records owned by another user in the controllers that implement those checks.
- The API does not define a frontend interface in the supplied project files.
- The project does not include automated API tests; the `npm test` script is currently a placeholder.
- The controllers generate sequential-looking IDs by checking existing documents. This approach is simple for a small project but may need improvement if many users create records at the same time.

## 12. Conclusion

Bonilla SIA IM provides a REST API for managing movie-related information using Express and Firebase. It separates routes, controllers, authentication middleware, and Firebase configuration into different files. This structure makes the backend easier to understand and maintain. Firebase Authentication protects write operations, while Cloud Firestore stores the movie system's records.

---

**Documentation based on the contents of the supplied `Bonilla_SIA_IM` ZIP project.**
