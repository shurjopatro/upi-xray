# upi-xray
# 🔍 UPI X-RAY

### See what you're actually authorising.

UPI X-RAY is an AI-powered UPI payment intelligence and pre-payment fraud prevention platform designed to help people understand the transactions they are about to authorise.

It addresses a critical problem in digital payments: the difference between what someone claims a payment will do and what the underlying payment request actually encodes.

### 💡 The Three-Way Truth Engine

UPI X-RAY compares three independent sources of payment information:

- **The Claim:** What were you told? Extracts payment instructions, claimed amounts, intended recipients and scam-related language.
- **The Payment Intent:** What does the QR code or UPI payment link actually encode? Decodes supported UPI parameters and transaction details.
- **The Beneficiary:** Who does the user's UPI application display as the recipient? Compares user-provided beneficiary evidence against the intended recipient.

The engine identifies inconsistencies and provides explainable recommendations before a user authorises a payment.

### ✨ Key Features

- UPI QR code decoding and payment-intent extraction.
- UPI payment URI parsing.
- AI-assisted scam-message interpretation using Gemini.
- Deterministic payment direction and amount mismatch detection.
- Beneficiary discrepancy analysis.
- Payer and recipient protection workflows.
- Payment evidence consistency checks.
- Explainable transaction investigation reports.
- Synthetic demonstration scenarios.

### 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js | Application framework |
| TypeScript | Application logic |
| Tailwind CSS | UI styling |
| Gemini API | Natural-language analysis |
| jsQR | QR code decoding |
| Zod | Data validation |
| Lucide React | Icons |
| Vercel | Deployment |

### 🎯 Project Objective

Our goal is to make digital payment instructions more transparent and help users recognise discrepancies before money moves.

UPI X-RAY does not directly access bank accounts, authenticate beneficiaries independently or block UPI transactions. Its findings are based on the evidence provided by the user and the information successfully extracted by the application.

**READ. REVEAL. VERIFY.**

Built as a fintech cybersecurity innovation project.
