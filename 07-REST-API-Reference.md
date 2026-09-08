# 07. REST API Reference

The Sink Cloudflare Worker backend exposes endpoints conforming to the KOReader Kosync REST specification, alongside extended endpoints for pairing sessions, cloud library management, and X-Ray caching.

---

## Authentication & Headers

Protected endpoints require the standard Kosync authentication headers:

| Header | Description |
|---|---|
| `x-auth-user` | Account username |
| `x-auth-key` | Account password or persistent `sync_key` |
| `Content-Type` | `application/json` |

---

## Health & Status Endpoints

### 1. Root Service Info
```http
GET / HTTP/1.1
Accept: application/json
```
- Returns service status and backend version. If requested from a browser (`Accept: text/html`), returns the pairing web dashboard.
- **Response `200 OK`**:
  ```json
  {
    "service": "Sink KOReader Sync Server",
    "status": "running",
    "version": "1.1.0",
    "docs": "https://github.com/ultimatejimmy/sink"
  }
  ```

### 2. Health Checks
```http
GET /health HTTP/1.1
GET /healthcheck HTTP/1.1
```
- **Response `200 OK`**:
  ```json
  {
    "state": "OK",
    "service": "sink-backend",
    "version": "1.1.0"
  }
  ```

---

## Pairing Session Endpoints

### 1. Create Pairing Session
```http
POST /api/session/create HTTP/1.1
```
- **Auth**: None
- **Response `200 OK`**:
  ```json
  {
    "success": true,
    "session_id": "K9X2P4",
    "expires_in": 600
  }
  ```

### 2. Poll Pairing Status
```http
GET /api/session/:session_id/poll HTTP/1.1
```
- **Auth**: None
- **Response `204 No Content`**: Device is still waiting for browser confirmation.
- **Response `200 OK`**: Device paired successfully.
  ```json
  {
    "success": true,
    "status": "ready",
    "username": "primary_reader",
    "userkey": "sink_key_xxxxxxxx",
    "server_url": "https://sink.example.workers.dev"
  }
  ```

### 3. Submit Pairing Confirmation (Browser)
```http
POST /api/session/:session_id/submit HTTP/1.1
Content-Type: application/json
```
- **Payload**:
  ```json
  {
    "username": "primary_reader",
    "userkey": ""
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "success": true,
    "message": "Device paired successfully! Your e-reader will automatically connect."
  }
  ```

---

## User Management Endpoints

### 1. Register User
```http
POST /users/create HTTP/1.1
Content-Type: application/json
```
- **Payload**:
  ```json
  {
    "username": "my_user",
    "password": "my_secure_password"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "username": "my_user",
    "message": "User created successfully"
  }
  ```

### 2. Authenticate User
```http
GET /users/auth HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```
- **Response `200 OK`**:
  ```json
  {
    "authorized": "OK"
  }
  ```

---

## Reading Progress Endpoints (Kosync Compliant)

### 1. Retrieve Progress
```http
GET /syncs/progress/:document_hash?title=Dune&authors=Frank+Herbert HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```
- **Query Parameters**:
  - `title` *(optional)*: Book title for canonical matching
  - `authors` *(optional)*: Book authors
  - `book_key` *(optional)*: Canonical normalized key
  - `alt_hashes` *(optional)*: Comma-separated list of alternative checksums
- **Response `200 OK`**:
  ```json
  {
    "document": "e2fc714c4727ee9395f324cd2e7f331f",
    "percentage": 0.425,
    "progress": "/6/14[chapter_4]!/4/2/1:0",
    "device": "Kindle Paperwhite 5",
    "device_id": "kindle_pw5_bedroom",
    "timestamp": 1718000000
  }
  ```
  *(Returns `{}` if no progress exists yet).*

### 2. Update Progress
```http
PUT /syncs/progress HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
Content-Type: application/json
```
- **Payload**:
  ```json
  {
    "document": "e2fc714c4727ee9395f324cd2e7f331f",
    "percentage": 0.43,
    "progress": "/6/14[chapter_4]!/4/2/18:0",
    "device": "Kindle Paperwhite 5",
    "device_id": "kindle_pw5_bedroom",
    "title": "Dune",
    "authors": "Frank Herbert"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "document": "e2fc714c4727ee9395f324cd2e7f331f",
    "timestamp": 1718000120
  }
  ```

---

## Device & Library Management

### 1. List Paired Devices
```http
GET /syncs/devices HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```
- **Response `200 OK`**:
  ```json
  {
    "devices": [
      {
        "device_id": "kindle_paperwhite_5",
        "device_name": "Kindle Paperwhite 5",
        "last_seen": 1718000120
      },
      {
        "device_id": "android_phone",
        "device_name": "Android KOReader",
        "last_seen": 1717900000
      }
    ]
  }
  ```

### 2. List Books in Cloud Library
```http
GET /syncs/books HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```
- **Response `200 OK`**:
  ```json
  {
    "books": [
      {
        "document_hash": "e2fc714c4727ee9395f324cd2e7f331f",
        "title": "Dune",
        "authors": "Frank Herbert",
        "percentage": 0.43,
        "timestamp": 1718000120
      }
    ]
  }
  ```

### 3. Delete Book Progress
```http
DELETE /syncs/books/:document_hash HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```
- **Response `200 OK`**: `{"success": true}`

---

## X-Ray Cache Endpoints

### 1. Get X-Ray Cache
```http
GET /syncs/xray/:document_hash HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
```

### 2. Upsert X-Ray Cache
```http
PUT /syncs/xray HTTP/1.1
x-auth-user: my_user
x-auth-key: my_secure_password
Content-Type: application/json
```
- **Payload**:
  ```json
  {
    "document": "e2fc714c4727ee9395f324cd2e7f331f",
    "book_key": "dune::frank_herbert",
    "cache_data": "{\"characters\":[...]}"
  }
  ```

---

[&larr; 06. Sync Features & Lifecycle](06-Sync-Features-and-Lifecycle) | [Next: 08. Troubleshooting & FAQ &rarr;](08-Troubleshooting-and-FAQ)
