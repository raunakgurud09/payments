<div align="center">

# Payments

**Razorpay payment integration — React frontend, Node.js backend, TypeScript throughout.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

A reference implementation for wiring Razorpay into a full-stack TypeScript app.

</div>

---

## Payment flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as React
    participant S as Node.js Server
    participant RZ as Razorpay

    U->>R: Click "Pay Now"
    R->>S: POST /api/create-order
    S->>RZ: Create order (amount, currency)
    RZ-->>S: order_id
    S-->>R: order_id + key
    R->>RZ: Open Razorpay Checkout
    U->>RZ: Complete payment
    RZ-->>S: Webhook — payment.captured
    S->>S: Verify HMAC signature
    S-->>R: Payment confirmed
```

## Stack

| Layer | Tech |
|---|---|
| Frontend | React + TypeScript |
| Backend | Node.js + Express + TypeScript |
| Payments | Razorpay SDK |
| Package manager | pnpm |

## Getting Started

```bash
git clone https://github.com/raunakgurud09/payments.git
```

Get test API keys from the [Razorpay Dashboard](https://dashboard.razorpay.com).

**Server**

```bash
cd server
cp .env.sample .env
# Add RAZORPAY_KEY_ID and RAZORPAY_KEY_SECRET to .env
pnpm install
pnpm start
```

**Client**

```bash
cd client
pnpm install
pnpm start
```

Open `http://localhost:5173`.

## License

MIT