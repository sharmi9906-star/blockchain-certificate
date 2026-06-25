# Blockchain-Based Academic Certificate Verification System

An institutional-grade, secure, full-stack Academic Certificate Verification System. This application enables university administrators to securely issue academic certificates, generate unique SHA-256 cryptographic signatures for each credential, store records in a database, and provides a public verification portal where employers and institutions can search a certificate ID to instantly verify its authenticity and check for revocation or tampering.

---

## Key Features

1. **Cryptographic Integrity (SHA-256 Hashing)**:
   - When a certificate is generated, a SHA-256 hash checksum is computed using the student name, roll number, degree, department, and graduation year.
   - Upon verification, the system recalculates the signature. If data is modified inside the database, the signature mismatches and a `Tampered Certificate` alert is shown.

2. **Automated Database Fallback**:
   - Out-of-the-box local running! If a local MongoDB instance is not detected, the system automatically falls back to a JSON-based file storage database located at `database/fallback_db.json`.

3. **Admin Dashboard Analytics**:
   - Visual statistics tracking total generated certificates, valid certificates, and revoked certificates.
   - Interactive certificate listing with Search/Filter by student name or roll number.

4. **Revocation Control (Status Management)**:
   - Administrators can mark individual certificates as `Valid` or `Revoked`.
   - Revoked certificates fail verification checks and display an warning stamp overlay.

5. **Client-Side QR Code & PDF Exports**:
   - Generates a unique verification QR Code for each certificate linking back to the verification details portal.
   - Beautiful academic-themed layout downloadable as a landscape A4 PDF via `html2pdf.js`.

6. **Secured Administrative Actions**:
   - Protected routes using JWT authentication.
   - Generation, Revocation, and Deletion actions are recorded in a system-wide `Audit Log` trail.

---

## Tech Stack

- **Frontend**: Responsive Vanilla HTML5, CSS3 (Premium academic styling), JavaScript (ES6)
- **Backend**: Node.js + Express.js (MVC Architecture)
- **Database**: MongoDB (via Mongoose) with local JSON file storage fallback
- **Libraries**:
  - Hashing: Node.js native `crypto` module
  - Auth: `bcryptjs` (passwords) and `jsonwebtoken` (JWT sessions)
  - Exports: `html2pdf.js` (PDF compiling) and `qrcode.js` (QR Code rendering)

---

## Directory Structure

```text
CertificateVerification
├── backend
│   ├── controllers
│   │   ├── authController.js        # Admin auth login
│   │   └── certificateController.js # Certificate actions, audit, and analytics
│   ├── middleware
│   │   └── authMiddleware.js        # JWT route guard
│   ├── models
│   │   ├── Admin.js                 # Admin model schema
│   │   ├── AuditLog.js              # Audit trail schema
│   │   └── Certificate.js           # Certificate details schema
│   ├── routes
│   │   ├── authRoutes.js            # Auth API routes
│   │   └── certificateRoutes.js     # Certificate API routes
│   ├── server.js                    # Express entry point & static server
│   └── test.js                      # Automated verification test suite
│
├── database
│   ├── db.js                        # DB connection & JSON fallback config
│   └── certificateService.js        # Isolated Service Abstraction
│
├── frontend
│   ├── components
│   │   └── navbar.js                # Dynamic shared header navbar component
│   ├── pages
│   │   ├── CertificateDetails       # Visual Certificate and download page
│   │   │   ├── index.html
│   │   │   └── details.js
│   │   ├── Dashboard                # Admin Dashboard table & statistics
│   │   │   ├── index.html
│   │   │   └── dashboard.js
│   │   ├── GenerateCertificate      # Issue certificate form
│   │   │   ├── index.html
│   │   │   └── generate.js
│   │   ├── Login                    # Administrator login portal
│   │   │   ├── index.html
│   │   │   └── login.js
│   │   └── VerifyCertificate        # Public search verification page
│   │       ├── index.html
│   │       └── verify.js
│   └── styles
│       └── main.css                 # Consolidated styling sheet
│
├── .env                             # Environment configuration template
├── package.json                     # Dependency manifests
└── README.md                        # Documentation
```

---

## Installation & Running

Follow these steps to set up and start the application locally:

### 1. Prerequisites
- **Node.js**: (Version 16.0.0 or higher is recommended)
- **NPM** (comes with Node.js)
- *Optional*: **MongoDB** running locally on default port `27017` (not required, local file database is used as a fallback).

### 2. Extract & Install Dependencies
Open your terminal inside the project root folder and execute:
```bash
npm install
```

### 3. Start the Server
Start the Express server:
```bash
npm start
```
Upon launching, the console will print:
```text
[Database] Attempting to connect to MongoDB...
[Database] MongoDB connection failed: ...
[Database] WARNING: Falling back to local file-based database (JSON storage).
[Database] Initialized fallback JSON database at: ...\database\fallback_db.json
[Database] Seeded fallback DB admin account: admin
=============================================================
  Academic Certificate Verification System Server is Running!
  Port: http://localhost:3000
=============================================================
```

### 4. Access the Application
Open your web browser and navigate to:
- **Public Verification Portal**: [http://localhost:3000](http://localhost:3000)
- **Admin Login Portal**: [http://localhost:3000/pages/Login/index.html](http://localhost:3000/pages/Login/index.html)

---

## Default Admin Credentials
For testing the Administrator Portal:
- **Username**: `admin`
- **Password**: `admin123`

---

## Automated Verification Testing
We have included a test suite script to verify the cryptographic hashing signature validation and service layer. You can run it via:
```bash
node backend/test.js
```

---

## Future Blockchain Integration
The architecture is designed to be **blockchain-ready**. 
The database storage mechanisms are isolated entirely in `database/certificateService.js`. By abstracting `createCertificate()` and `verifyCertificate()` into this service file, the backend controller (`backend/controllers/certificateController.js`) remains decoupled from the storage layer. 

To replace MongoDB with a distributed ledger (e.g. Ethereum or Hyperledger Fabric) in the future:
1. Replace Mongoose queries inside `database/certificateService.js` with smart contract interactions via `web3.js` or `ethers.js`.
2. Connect to the blockchain network RPC URL (e.g. Infura or a local Hardhat node).
3. The remaining controllers, routes, and frontend components will function seamlessly without any modification.
