Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done

# Kindshare 3.0

A decentralized community marketplace that encourages local sharing through a community token economy.
KindShare is a Web3-powered platform where community members can exchange unused items using an ERC-20 community token instead of traditional payments.
Instead of letting reusable items go to waste, residents can list them with token prices, trade with neighbors, and earn additional rewards for contributing to an active and sustainable community.
The platform automatically rewards new users with welcome tokens and incentivizes active participation through community token rewards.
This project was built during ETHToronto 2024 Hackathon and is deployed on a public Ethereum test network.

## Features
- List unused items for community tokens

- Purchase items using ERC-20 KinS Token

- Automatic welcome token rewards for new users

- Community activity incentive mechanism

- Secure Solidity smart contracts

- Blockchain transaction history

- Wallet integration

- Decentralized token economy

## Repository

- **GitHub**: https://github.com/LeiaDing/Kindshare3.0
- **Default branch**: `main`

## Tech Stack

### Frontend
- React 18
- React Router DOM
- Redux Toolkit / React Redux
- MDBReact
- Chart.js via `react-chartjs-2`
- CRA (`react-scripts`)

### Backend
- Node.js (ES Modules)
- Express
- MongoDB + Mongoose
- JWT Authentication
- Stripe
- Cloudinary
- Nodemailer

## Project Structure

```text
Kindshare3.0/
├── backend/
│   ├── app.js
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── seeder/
│   └── utils/
├── frontend/
│   ├── build/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── README.md
├── package.json
└── package-lock.json
```

## Prerequisites

Make sure you have installed:

- Node.js (LTS recommended)
- npm
- MongoDB (local or cloud instance)

## Installation

Clone the repository and install dependencies for both root (backend) and frontend.

```bash
git clone https://github.com/LeiaDing/Kindshare3.0.git
cd Kindshare3.0

# Install backend dependencies (root)
npm install

# Install frontend dependencies
cd frontend
npm install
cd ..
```

## Environment Variables

Create a `.env` file in the project root (same level as `backend/`) and configure values based on your environment.

Typical variables for this stack include:

```env
NODE_ENV=DEVELOPMENT
PORT=4000
DB_URI=<your_mongodb_connection_string>
JWT_SECRET=<your_jwt_secret>
JWT_EXPIRES_TIME=<jwt_expiration>
COOKIE_EXPIRES_TIME=<cookie_days>
SMTP_HOST=<smtp_host>
SMTP_PORT=<smtp_port>
SMTP_EMAIL=<smtp_email>
SMTP_PASSWORD=<smtp_password>
SMTP_FROM_EMAIL=<from_email>
SMTP_FROM_NAME=<from_name>
CLOUDINARY_CLOUD_NAME=<cloudinary_cloud_name>
CLOUDINARY_API_KEY=<cloudinary_api_key>
CLOUDINARY_API_SECRET=<cloudinary_api_secret>
STRIPE_SECRET_KEY=<stripe_secret_key>
STRIPE_API_KEY=<stripe_publishable_key>
```

> Notes:
> - The frontend is configured with proxy `http://localhost:4000` in `frontend/package.json`.
> - Keep all secrets out of source control.

## Running the App

### 1) Start backend (root)

```bash
npm run dev
```

Backend scripts from root `package.json`:
- `npm start` → run backend with Node
- `npm run dev` → run backend with Nodemon (`NODE_ENV=DEVELOPMENT`)
- `npm run prod` → run backend with Nodemon (`NODE_ENV=PRODUCTION`)
- `npm run seeder` → run database seeder

### 2) Start frontend

In another terminal:

```bash
cd frontend
npm start
```

Frontend scripts:
- `npm start`
- `npm run build`
- `npm test`

## Build

To create a production build for frontend:

```bash
cd frontend
npm run build
```

## API + Client Development Workflow

- Backend runs on: `http://localhost:4000`
- Frontend runs on: `http://localhost:3000`
- Frontend API calls are proxied to backend via CRA proxy setting.

## Seeding Data

To run the seeder from the project root:

```bash
npm run seeder
```

Make sure your database connection variables are configured first.

## License

This project is currently licensed as **ISC** according to `package.json`.

---


