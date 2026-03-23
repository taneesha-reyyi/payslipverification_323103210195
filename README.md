# PayChain — Blockchain Payslip Verification System

A blockchain based payslip generation and verification system
that solves the real world problem of fake payslips being
submitted to banks, landlords, visa offices and employers.
## Problem It Solves
People edit their payslip PDFs and submit fake salary proofs to:
- Banks for home loans and personal loans
- Landlords for house rentals
- Visa offices for foreign travel
- Employers for salary negotiation
- Colleges for scholarships and fee concessions

PayChain makes every payslip tamper proof by locking it
on blockchain. Anyone can verify instantly.
## How It Works
### HR generates payslip:
1. HR opens PayChain and connects MetaMask wallet
2. HR fills employee salary details
3. System calculates SHA-256 hash of payslip data
4. MetaMask signs and sends transaction to Ganache blockchain
5. Hash is stored on blockchain permanently
6. Full details are saved in MongoDB
7. Employee receives payslip PDF with blockchain hash printed on it

### Anyone verifies payslip:
1. Open the public verifier page
2. Enter Employee ID and paste the hash from PDF
3. System checks blockchain in under 1 second
4. Shows GENUINE or FAKE instantly
5. No login needed — anyone can verify
## Features
- Generate payslips on blockchain with MetaMask
- SHA-256 hash verification
- Download professional payslip as PDF
- Employee portal to view full payslip history
- Public verifier page — no login needed
- GENUINE or FAKE result in under 1 second
- Tamper proof — editing PDF changes the hash
## Tech Stack

| Layer | Technology |
|-------|-----------|
| Smart Contract | Solidity |
| Local Blockchain | Ganache |
| Deploy Tool | Truffle |
| Backend | Python Flask |
| Blockchain Library | web3.py |
| Database | MongoDB |
| Hashing | SHA-256 (hashlib) |
| Frontend | HTML + CSS + JavaScript |
| Wallet | MetaMask + Web3.js |
## Project Structure
```
paychain/
├── contracts/
│   └── PayslipContract.sol    ← Smart contract
├── migrations/
│   └── 2_deploy_payslip.js    ← Deploy script
├── backend/
│   ├── app.py                 ← Flask server
│   ├── db.py                  ← MongoDB connection
│   ├── hash_helper.py         ← SHA-256 hashing
│   ├── generate_pdf.py        ← PDF generation
│   └── templates/
│       ├── hr.html            ← HR Dashboard
│       ├── employee.html      ← Employee Portal
│       └── verify.html        ← Public Verifier
└── truffle-config.js          ← Ganache config
```

---

## How To Run

### Requirements
- Node.js
- Python 3
- Ganache
- Truffle
- MongoDB
- MetaMask Chrome extension

### Installation
```bash
pip install flask web3 pymongo flask-cors reportlab
npm install -g truffle
```

### Run
```bash
# Step 1 — Open Ganache and click Quickstart

# Step 2 — Deploy smart contract
truffle migrate --network development

# Step 3 — Start backend
cd backend
python app.py

# Step 4 — Open browser
http://127.0.0.1:5000
```
## Pages
| Page | URL | Purpose |
|------|-----|---------|
| HR Dashboard | /hr | Generate payslips |
| Employee Portal | /employee | View payslip history |
| Public Verifier | /verify | Verify GENUINE or FAKE |
## Real World Use Cases
- Banks verify salary before loan approval
- Landlords verify income before renting
- Visa offices verify employment proof
- Employers verify previous salary
- Colleges verify family income for scholarships
- Courts verify income in legal cases
- ## Team

Built as a term project using blockchain technology
to solve the real world problem of payslip fraud.
