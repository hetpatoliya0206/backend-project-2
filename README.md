# Backend Project 2 - Database Integration (CRUD)
This project is built using Node.js, Express.js, and MongoDB as part of Backend Development Project 2.

## Features
- MongoDB Atlas cloud database connection
- Mongoose ODM integration
- User Schema design
- Full CRUD operations (Create, Read, Update, Delete)
- Data validation
- Duplicate email prevention (409 Conflict)
- Proper HTTP status codes
- Postman API testing

---

## Technologies Used
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- dotenv
- Postman
- Git & GitHub

---

## Installation
Clone the repository:
```bash
git clone https://github.com/hetpatoliya0206/backend-project-2.git
```
Move into project folder:
```bash
cd backend-project-2
```
Install dependencies:
```bash
npm install
```
Create `.env` file:
```env
MONGO_URI=your_mongodb_connection_string
PORT=3000
```
Start server:
```bash
npm run dev
```

---

## Server Runs On
```bash
http://localhost:3000
```

---

## API Endpoints

### Home Route
```http
GET /
```

### Create User
```http
POST /users
```
Example Request Body:
```json
{
  "name": "Het Patoliya",
  "email": "het@test.com",
  "age": 21
}
```

### Get All Users
```http
GET /users
```

### Get Single User
```http
GET /users/:id
```

### Update User
```http
PUT /users/:id
```
Example Request Body:
```json
{
  "age": 22
}
```

### Delete User
```http
DELETE /users/:id
```

---

## Sample JSON Responses

### Success (201 Created)
```json
{
  "success": true,
  "data": {
    "name": "Het Patoliya",
    "email": "het@test.com",
    "age": 21,
    "is_active": true
  }
}
```

### Duplicate Email (409 Conflict)
```json
{
  "success": false,
  "message": "Email already exists"
}
```

---

## Author
Het Patoliya
