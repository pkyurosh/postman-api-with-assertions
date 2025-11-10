# CRUD with Assertions - Postman API Collection

This repository contains a **Postman API Collection** demonstrating complete CRUD (Create, Read, Update, Delete) operations with assertions using a local JSON server.  
It is designed for learning and automation practice with Postman, covering request chaining, random data generation, and response validation.

---

## 📂 Collection Overview

### CRUD with Assertions
This collection includes the following requests:

1. **POST (Create Data)** – Adds a new employee record dynamically using random data.  
   - Generates random names and emails in *Pre-request Scripts*.  
   - Saves the newly created employee ID in an environment variable (`env_id`).  
   - Validates response code **201**.

2. **GET (Retrieve Data)** – Fetches the employee record using the stored `env_id`.  
   - Asserts that the response status code is **200**.

3. **PUT (Replace Data)** – Replaces the entire employee record with new data using the same `env_id`.

4. **PATCH (Update Data)** – Updates specific fields of the employee record (e.g., region, phone number).

5. **DELETE (Remove Data)** – Deletes the employee record created earlier.

---

## 🧠 Concepts Covered

- CRUD operations (Create, Read, Update, Delete)
- Dynamic variable handling with environment variables
- Random data generation using `Math.random()`
- Chaining requests using stored response values
- Assertions using `pm.test()`
- Pre-request scripting for automation

---

## 🧩 Example URL Used

http://localhost:3000


---

## ⚙️ How to Run the Local Server

### 1. Install Node.js
Make sure you have **Node.js** installed.

```bash
node -v

---
## ⚙️ Install json server 

### 2. Install json server globally
npm install -g json-server

---
## Run json server
json-server --watch employees.json
