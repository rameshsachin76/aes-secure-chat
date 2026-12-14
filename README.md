# AES Secure Chat

A real-time chat app where every message is **encrypted with AES in the browser** before it is sent over the network. The server only relays encrypted text, so it never sees the plain message or the secret key.

## How it works

1. Both users type the same **shared secret key** in their browser.
2. When a user sends a message, the browser encrypts it with AES (CryptoJS) using that key.
3. The encrypted text is sent to the server over a Socket.IO (WebSocket) connection.
4. The server broadcasts the encrypted text to all connected users.
5. Each browser tries to decrypt it with its own key. Same key shows the message. A wrong key shows `[Cannot Decrypt - Wrong Key]`.

```
Browser A --(AES encrypt)--> Server (relay only) --> Browser B --(AES decrypt)--> readable message
```

## Tech stack

- Node.js, Express 5
- Socket.IO 4 (real-time messaging)
- CryptoJS 4.1.1 (AES encryption, loaded from cdnjs)
- HTML, CSS, JavaScript frontend

## Run locally

Requirements: [Node.js](https://nodejs.org/) 18 or newer.

```bash
git clone https://github.com/<your-username>/aes-secure-chat.git
cd aes-secure-chat
npm install
npm start
```

Open `http://localhost:5000` in two browser tabs (or two devices on the same network), enter the **same secret key** in both, and start chatting.

To test the wrong-key case, enter a different key in one tab and watch the message fail to decrypt.

## Project structure

```
aes-secure-chat/
├── index.js          # Express + Socket.IO server (relays messages)
├── public/
│   └── index.html    # Chat UI + AES encrypt/decrypt in the browser
├── package.json
└── README.md
```

## Security notes and limitations

This is a learning project, not a production messenger.

- The secret key is shared manually. There is no key exchange.
- CryptoJS passphrase mode derives the AES key with a weak legacy method. A stronger design would use PBKDF2 or Argon2 for key derivation, and AES-GCM for authenticated encryption.
- There is no user login or message history. Messages are broadcast to everyone connected.
- The CryptoJS script loads from a CDN. For stricter security, serve it locally.

## Future improvements

- User login and private rooms
- Proper key exchange (Diffie-Hellman) instead of a manually shared key
- AES-GCM with PBKDF2 key derivation (Web Crypto API)
- Message history in an encrypted database
