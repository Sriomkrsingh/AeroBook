# ✈️ Flights-Booking-Service

### A Scalable Backend Microservice | Node.js · Express.js · Sequelize ORM

A backend microservice designed to handle flight management and booking operations using a modular, layered architecture. The application focuses on clean code organization, reliable database interactions, and handling concurrent booking requests while maintaining data consistency.

---

## 🚀 Key Features

- **Flight Management:** REST APIs for managing flight-related resources.
- **Booking Management:** Handles flight booking operations through dedicated business logic.
- **Database Integration:** Uses Sequelize ORM for structured database interactions.
- **Modular Architecture:** Separates routes, controllers, services, and repositories.
- **Error Handling:** Organized error handling and request processing through middleware.

## ⚡ Backend Engineering Concepts

The project explores important backend engineering concepts used in real-world booking systems.

- **Concurrency Handling:** Handles simultaneous booking requests and prevents race conditions during booking operations.

- **Row-Level Locking:** Uses database row-level locking (`FOR UPDATE`) to prevent concurrent transactions from modifying the same locked records.

- **Idempotency:** Uses idempotency keys to prevent duplicate booking operations when clients retry requests.

- **Database Transactions:** Maintains data consistency by grouping related database operations into atomic transactions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| Sequelize ORM | Database interaction |
| MySQL | Relational database |
| JavaScript | Programming language |
| dotenv | Environment configuration |

## 🏗️ System Architecture

The application follows a layered architecture to separate responsibilities and improve maintainability.

```text
              Client
                 |
                 v
               Routes
                 |
                 v
             Middlewares
                 |
                 v
             Controllers
                 |
                 v
               Services
            (Business Logic)
                 |
                 v
             Repositories
            (Database Layer)
                 |
                 v
              Database
```

### Project Structure

```text
Flights-Service/
│
├── src/
│   ├── config/
│   ├── routes/
│   ├── middlewares/
│   ├── controllers/
│   ├── repositories/
│   ├── services/
│   └── utils/
│
├── migrations/
├── seeders/
├── package.json
├── package-lock.json
├── .env
└── README.md
```

`src` -> Inside the src folder all the actual source code regarding the project will reside, this will not include any kind of tests. (You might want to make separate tests folder)

Lets take a look inside the `src` folder

 - `config` -> In this folder anything and everything regarding any configurations or setup of a library or module will be done. For example: setting up `dotenv` so that we can use the environment variables anywhere in a cleaner fashion, this is done in the `server-config.js`. One more example can be to setup you logging library that can help you to prepare meaningful logs, so configuration for this library should also be done here. 

 - `routes` -> In the routes folder, we register a route and the corresponding middleware and controllers to it. 

 - `middlewares` -> they are just going to intercept the incoming requests where we can write our validators, authenticators etc. 

 - `controllers` -> they are kind of the last middlewares as post them you call you business layer to execute the budiness logic. In controllers we just receive the incoming requests and data and then pass it to the business layer, and once business layer returns an output, we structure the API response in controllers and send the output. 

 - `repositories` -> this folder contains all the logic using which we interact the DB by writing queries, all the raw queries or ORM queries will go here.

 - `services` -> contains the buiness logic and interacts with repositories for data from the database

 - `utils` -> contains helper methods, error classes etc.

 ```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/singhsanket143/AeroBook.git
```

### 2. Navigate to the Project

```bash
cd Flights-Service
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=4000
```

Add the required database configuration according to your application setup.

### 5. Initialize Sequelize

Navigate to the appropriate directory and initialize Sequelize if it has not already been initialized:

```bash
npx sequelize init
```
### 7. Start the Development Server

```bash
npm run dev
```

---

## 📌 API Documentation

Document the available endpoints here as the project develops.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/...` | Retrieve resources |
| POST | `/api/v1/...` | Create resources |
| PATCH | `/api/v1/...` | Update resources |
| DELETE | `/api/v1/...` | Delete resources |

*Replace the example routes with actual implemented endpoints.*

-

## 👨‍💻 Author

**Sriom Singh**


