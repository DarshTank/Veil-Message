# Veil

**Anonymous messaging with end-to-end encrypted private chat.**

Veil lets anyone send you an anonymous message through your public link. When two users connect, they get a private 1:1 chat that is encrypted in the browser, so the server stores only ciphertext. Chat messages disappear after 24 hours.

Built with Next.js, TypeScript, MongoDB and the Web Crypto API.

---

## Features

- **Anonymous messages** — share your profile link or QR code and receive messages without knowing who sent them. Text or voice notes.
- **Burn after read** — a message can be set to delete itself, including any audio, the moment it is opened.
- **Ghost replies** — save reply templates for messages you get often.
- **Public board** — choose anonymous messages to show publicly on your profile.
- **Confessions** — a public, anonymous confession feed with reporting.
- **Connections** — send and accept connection requests, then chat privately.
- **End-to-end encrypted chat** — 1:1 chat locked in the browser with RSA-OAEP and AES-GCM. Read receipts, typing indicator and online status included.
- **24-hour disappearing messages** — enforced by a MongoDB TTL index.
- **AI toxicity shield** — an LLM scores a message's mood and toxicity, and offers a softened version of harsh messages.
- **AI question suggestions** — ideas for questions to ask someone.
- **Moderation** — admin dashboard to review reported messages and users, and to ban or suspend accounts, with email notices.
- **Auth** — Google sign-in, or email and password with OTP email verification and password reset.

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS, Radix UI, Framer Motion |
| Database | MongoDB with Mongoose |
| Auth | NextAuth (Google OAuth + credentials), bcrypt |
| Encryption | Web Crypto API in the browser; Node `crypto` on the server |
| AI | Groq (`openai/gpt-oss-120b`) with a backup key, Gemini as fallback |
| File storage | Vercel Blob (voice notes) |
| Email | Resend + React Email |
| Validation | Zod, React Hook Form |

---

## How the encryption works

Veil uses three layers of keys. Each layer protects the one below it.

```
6-digit chat PIN ──PBKDF2──► PIN key ──AES-GCM──► user's RSA private key
                                                         │
                         RSA-OAEP (one copy per user)    ▼
                                              room AES-256 key
                                                         │
                                      AES-GCM, new IV    ▼
                                               each chat message
```

1. **User keys.** On setup, the browser generates an RSA-OAEP 2048-bit key pair. The public key is stored on the server. The private key is encrypted with AES-256-GCM, using a key derived from the user's 6-digit chat PIN with PBKDF2-SHA256 (100,000 iterations, salted with the user id). Only that encrypted blob is stored on the server.
2. **Room key.** Each chat room gets a random AES-256-GCM key. The browser encrypts one copy with each participant's public key and stores both copies on the room.
3. **Messages.** Every message is encrypted with the room key and a fresh random 12-byte IV.

The server and database only ever see ciphertext and IVs for chat messages. See `src/helpers/clientCrypto.ts` and `src/context/E2eeContext.tsx`.

**Why RSA and AES together:** RSA solves sharing a key with someone without the server seeing it. AES-GCM is fast for the messages themselves and detects tampering. HTTPS uses the same hybrid idea.

### Data at rest on the server

Anonymous messages, emails, bios and ghost replies are encrypted on the server with AES-256 before saving (`src/lib/encryption.ts`). Because encrypted email can't be searched, a SHA-256 hash of the normalised email (`emailHash`) is stored as a lookup index. Passwords and OTP codes are hashed with bcrypt.

### Message expiry

- `ChatMessage` has a TTL index (`expireAfterSeconds: 86400`), so MongoDB deletes chat messages after 24 hours.
- The TTL monitor runs about once a minute, so the read API also filters to the last 24 hours.
- `/api/cleanup-messages` removes expired anonymous messages, confessions and voice notes. It can run on a schedule and is protected by `CRON_SECRET`.

### Known limitations

Being clear about what is not yet covered:

- **The toxicity shield sees plaintext.** When the shield is used, the draft is sent to the server and the LLM for scoring before it is encrypted. Planned: run moderation in the browser, or make it opt-in.
- **6-digit PIN.** A short PIN can be brute-forced offline by anyone holding the encrypted private key. Planned: longer passphrase and a stronger key-derivation function.
- **Key storage.** The decrypted private key is cached in `localStorage`. Planned: a non-extractable `CryptoKey` in IndexedDB.
- **No key verification.** Users can't yet compare key fingerprints (like Signal's safety numbers).
- **No forward secrecy.** One key per room for the life of the room.
- **Server-side field encryption uses AES-CBC.** Planned: switch to AES-GCM.
- **Real-time is polling.** Chat polls every 1 second in an active tab and every 8 seconds in a background tab.

---

## Project structure

```
src/
├── app/
│   ├── (app)/            # dashboard, chat, connections, board, confess, discover, admin
│   ├── (auth)/           # sign-in, sign-up, verify, forgot/reset password, setup
│   ├── api/              # route handlers (messages, chat, connections, admin, auth...)
│   └── u/[username]/     # public profile where anonymous messages are sent
├── components/           # UI components (shadcn/ui based)
├── context/              # AuthProvider, E2eeContext (key management)
├── helpers/              # clientCrypto.ts (Web Crypto wrappers), email helpers
├── lib/                  # db connection, server encryption, AI analyzer, Groq client
├── model/                # Mongoose models
└── schemas/              # Zod schemas
emails/                   # React Email templates
scripts/                  # admin and user seed scripts
```

---

## Getting started

### Prerequisites

- Node.js 20+
- A MongoDB database (for example MongoDB Atlas)
- API keys for Groq, Resend, Vercel Blob, and a Google OAuth client

### 1. Install

```bash
git clone https://github.com/DarshTank/Veil-Message.git
cd Veil-Message
npm install
```

### 2. Environment variables

Create a `.env` file in the project root:

```env
# Database
MONGODB_URI=

# Auth
NEXTAUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Server-side field encryption: 64 hex characters (32 bytes)
# node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
ENCRYPTION_KEY=

# AI
GROQ_API_KEY=
GROQ_BACKUP_API_KEY=     # optional, used if the primary key fails
GEMINI_API_KEY=          # optional fallback for message analysis

# Email
RESEND_API_KEY=

# Voice notes
BLOB_READ_WRITE_TOKEN=

# Scheduled cleanup (optional)
CRON_SECRET=

# Admin seed script
ADMIN_EMAIL=
ADMIN_USERNAME=admin
ADMIN_PASSWORD=
```

Never commit `.env`.

### 3. Create an admin account (optional)

```bash
npm run seed:admin
```

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Run the production build |
| `npm run lint` | Lint the code |
| `npm run seed:admin` | Create the first admin account from `.env` |

---

## Author

Built by [Darsh Tank](https://github.com/DarshTank).
