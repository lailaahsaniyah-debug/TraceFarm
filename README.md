<div align="center">

  <img src="docs/logo.png" alt="TraceFarm Logo" width="180" />

  <h1>🌱 TraceFarm</h1>

  <h3>Blockchain-Based Agricultural Product Traceability Platform</h3>

  <p><b>From Farm to Table — Transparent, Traceable, and Verifiable.</b></p>

  <p>
    TraceFarm is a blockchain-enabled agricultural traceability platform
    designed to improve transparency across the agricultural supply chain.
  </p>

  <p>
    The platform combines product tracking, QR code technology, PostgreSQL,
    and Solana blockchain verification to make agricultural product
    information more accessible and verifiable.
  </p>

  <a href="https://trace-farm-sigma.vercel.app/">🌐 Live Application</a>

</div>

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Target Users](#-target-users)
- [Key Features](#-key-features)
- [Application Screenshots](#-application-screenshots)
- [System Architecture](#-system-architecture)
- [How It Works](#-how-it-works)
- [Blockchain Integration](#-blockchain-integration)
- [Why Solana?](#-why-solana)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [Project Roadmap](#-project-roadmap)
- [Hackathon Participation](#-hackathon-participation)
- [Project Vision](#-project-vision)
- [Developer](#-developer)

---

## 🌍 Project Overview

TraceFarm is an agricultural product traceability application that enables users to register products, record supply chain activities, generate QR codes, and access blockchain-based verification evidence.

The platform connects agricultural product records with publicly accessible traceability pages, allowing consumers to explore available product information through QR codes.

TraceFarm is developed as a prototype to demonstrate how blockchain technology can support transparency and accountability in agricultural supply chains.

---

## ⚠️ Problem Statement

Agricultural supply chains often involve multiple stakeholders, making product information difficult to access and verify.

Several challenges include:

- Limited visibility into agricultural product journeys.
- Fragmented product and distribution records.
- Difficulty accessing product origin information.
- Limited transparency for consumers.
- Lack of independently verifiable digital records.

These challenges can reduce trust between producers, distributors, and consumers.

---

## 💡 Our Solution

TraceFarm provides a centralized agricultural traceability application supported by blockchain-based verification evidence.

The platform enables users to:

- Register agricultural products.
- Record product tracking activities.
- Generate unique product QR codes.
- Publish accessible product traceability information.
- Create verifiable blockchain transaction evidence.
- Monitor agricultural product records through a dashboard.

By combining conventional database storage with blockchain verification, TraceFarm aims to improve transparency without requiring every product record to be stored on-chain.

---

## 👥 Target Users

### Farmers and Producers

Register agricultural products and maintain product information.

### Distributors and Supply Chain Operators

Record and monitor product movement throughout the supply chain.

### Consumers

Access available agricultural product information through QR codes.

### Agricultural Organizations

Monitor product traceability records and verification evidence.

---

## 🚀 Key Features

### 1. Dashboard

Provides an overview of registered products and tracking activities.

### 2. Product Management

Allows administrators to register and manage agricultural product records.

### 3. Product Tracking

Records product journey information throughout the supply chain.

### 4. QR Code Generator

Generates product-specific QR codes that link to public traceability pages.

### 5. Public Traceability

Allows consumers to access available product information without using the admin dashboard.

### 6. Blockchain Verification

Integrates Solana Devnet to generate verifiable transaction evidence for product verification processes.

### 7. Global Search

Helps users locate product and tracking records.

### 8. Admin Settings

Provides browser-based profile preferences and in-app notification settings.

---

## 📸 Application Screenshots

### Dashboard

![TraceFarm Dashboard](docs/screenshots/dashboard.png)

### Product Management

![Product Management](<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/8ece96ab-1ed2-4037-a6d8-ad303f36b4b5" />
)

### Product Tracking

![Product Tracking](<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/5edebf9a-9e01-4772-9f44-1cbf04a46df3" />
)

### QR Code Generator

![QR Code Generator](<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/74eda985-3186-4c0f-a1dd-69c101a27faa" />
)

### Blockchain Verification

![Blockchain Verification](<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/bebf6d4c-a421-4360-9ef1-59982bbf6190" />
)

### Public Traceability Page

![Public Traceability](<img width="959" height="470" alt="image" src="https://github.com/user-attachments/assets/51243488-5e0b-4092-a172-31da397bc44f" />
)

---

## 🏗️ System Architecture

TraceFarm uses a three-layer architecture consisting of a frontend application, backend API, and data and blockchain services.

### Frontend Layer

- React
- Vite
- JavaScript

### Backend Layer

- Node.js
- Express.js
- REST API

### Data and Blockchain Layer

- PostgreSQL for product and tracking records.
- Solana Devnet for blockchain verification transactions.

### Architecture Flow

```text
Admin / Product Operator
          |
          v
    React Frontend
          |
          v
    Express Backend
          |
     -----+-----
     |         |
     v         v
 PostgreSQL  Solana Devnet
     |         |
     -----+-----
          |
          v
  Verification Evidence
          |
          v
 Public Traceability Page
          |
          v
       Consumer
```

---

## 🔄 How It Works

### Step 1 — Product Registration

An administrator registers an agricultural product through the TraceFarm dashboard.

### Step 2 — Product Tracking

Product journey information is recorded in the system.

### Step 3 — Blockchain Verification

The verification process creates transaction evidence on Solana Devnet.

### Step 4 — QR Code Generation

A QR code is generated for the registered product.

### Step 5 — Consumer Access

Consumers scan the QR code to access the public traceability page and available verification information.

---

## 🔗 Blockchain Integration

TraceFarm integrates Solana Devnet to provide verifiable blockchain transaction evidence.

## 🔗 Solana Transaction Proof

TraceFarm uses Solana Devnet to provide publicly inspectable blockchain transaction evidence.

A sample verification transaction can be viewed through Solana Explorer:

**Transaction Signature:**

`3RzdZD5fFwriXUDNhy75cwudxE1zc73eM2RYZoZ3GTjozoLjzw2S3GcftgMiDxVai4SdkMs3cr7bebZYxVkgCYmt`

🔍 [View Transaction on Solana Explorer](https://explorer.solana.com/tx/3RzdZD5fFwriXUDNhy75cwudxE1zc73eM2RYZoZ3GTjozoLjzw2S3GcftgMiDxVai4SdkMs3cr7bebZYxVkgCYmt?cluster=devnet)

This transaction serves as an example of blockchain verification evidence generated during the TraceFarm demonstration.

### Off-Chain Storage

PostgreSQL stores:

- Product information.
- Product tracking records.
- Application data.

### On-Chain Verification

Solana Devnet provides:

- Blockchain transaction evidence.
- Transaction signatures.
- Independently inspectable verification transactions.

This hybrid architecture separates application data storage from blockchain verification.

The current implementation uses Solana Devnet for development and demonstration purposes.

Blockchain verification provides evidence of recorded transactions, but does not independently guarantee the accuracy of the original agricultural data.

---

## ⚡ Why Solana?

Solana was selected for TraceFarm because of its:

- Fast transaction processing.
- Low transaction fees.
- Publicly inspectable transaction records.
- Developer-friendly integration through Solana Web3.js.
- Suitability for scalable blockchain-enabled applications.

These characteristics make Solana a promising foundation for agricultural traceability systems that may require frequent verification transactions.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend interface |
| Vite | Frontend development and build |
| JavaScript | Application programming |
| Node.js | Backend runtime |
| Express.js | REST API |
| PostgreSQL | Database |
| Solana Devnet | Blockchain verification |
| Solana Web3.js | Blockchain integration |
| Vercel | Frontend deployment |

---

## 📦 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/lailaahsaniyah-debug/TraceFarm.git
```

### 2. Open the Project

```bash
cd TraceFarm
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

Configure the required environment variables:

```env
DATABASE_URL=your_postgresql_connection_string
PORT=5000
SOLANA_NETWORK=devnet

### 5. Start the Backend

```bash
npm run server
```

### 6. Start the Frontend

Open another terminal and run:

```bash
npm run dev
```

### 7. Production Build

```bash
npm run build
```

---

## 🌐 Live Demo

Explore the deployed application:

**[Launch TraceFarm](https://trace-farm-sigma.vercel.app/)**

---

## 🎥 Video Demo

Watch the TraceFarm application demonstration:

[▶️ Watch TraceFarm Demo on YouTube](https://youtu.be/4EJnsu8m2Ms)

**Video Title:**

TraceFarm | Blockchain-Based Agricultural Traceability | Dev3pack Hackathon 2026

---

## 🗺️ Project Roadmap

### Phase 1 — Core Platform
- [x] Dashboard
- [x] Product management
- [x] Product tracking
- [x] QR code generation
- [x] Public traceability pages

### Phase 2 — Blockchain Integration
- [x] Solana Devnet integration
- [x] Blockchain verification evidence
- [x] Transaction verification

### Phase 3 — Platform Improvement
- [ ] Role-based authentication
- [ ] Enhanced supply chain analytics
- [ ] Improved verification workflow
- [ ] Mobile interface optimization
- [ ] Expanded documentation and testing

### Phase 4 — Future Development
- [ ] Multi-stakeholder collaboration
- [ ] Advanced product journey visualization
- [ ] Mainnet readiness assessment
- [ ] Pilot testing with agricultural stakeholders

---

## 🏆 Hackathon Participation

**Dev3pack Hackathon 2026**

- Project: TraceFarm
- Category: Real World Assets (RWA)
- Prize Track: Best App Overall on Solana
- Blockchain Network: Solana Devnet
- Submission Status: Submitted

TraceFarm was developed and submitted as an agricultural traceability innovation exploring blockchain technology for real-world supply chain transparency.

---

## 🎯 Project Vision

Our vision is to build a more transparent, accessible, and trustworthy agricultural supply chain.

TraceFarm aims to bridge the gap between agricultural producers and consumers through digital traceability and blockchain-based verification.

---

## 👩‍💻 Developer

**Lailatul Ahsaniyah**

Project Developer — TraceFarm

- GitHub: [lailaahsaniyah-debug](https://github.com/lailaahsaniyah-debug)
- Project: [TraceFarm Repository](https://github.com/lailaahsaniyah-debug/TraceFarm)

---

## 📄 Project Status


TraceFarm is an actively developed prototype.

The application is currently designed for demonstration and development purposes using Solana Devnet.

---

## 📜 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

🌱 **TraceFarm — Bringing Transparency from Farm to Table.**

Built with React, PostgreSQL, and Solana.

</div>

🌱 **TraceFarm — Bringing Transparency from Farm to Table.**
