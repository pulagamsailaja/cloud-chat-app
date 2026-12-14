# Real-Time Cloud Chat Application

A real-time chat app with private and group messaging and instant message synchronization, built on Firebase and deployed on Firebase Hosting.

**Live demo:** https://cloud-chat-app-34362.web.app/

<!-- Add 1-2 screenshots or a short GIF here, for example:
![Chat view](screenshots/chat.png)
-->

## Features
- **Sign-in:** OAuth login with Google and GitHub
- **Messaging:** private and group chat with real-time synchronization
- **Presence:** typing indicators, read receipts, and online/offline status
- **Notifications:** push notifications with Firebase Cloud Messaging and a service worker
- **Progressive Web App:** installable, with offline caching
- **Themes:** dark and light mode

## Tech Stack
| Area | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (ES modules) |
| Auth | Firebase Authentication (Google and GitHub providers) |
| Database | Firebase Realtime Database |
| Notifications | Firebase Cloud Messaging, service worker |
| Hosting | Firebase Hosting |
| Other | PWA (web app manifest, service worker) |

## How It Works
- Users sign in with Firebase Authentication, and each message is stored in Realtime Database with the sender's identity.
- Clients subscribe to database changes, so new messages appear instantly without refreshing.
- Online/offline presence uses Realtime Database disconnect handling, and typing indicators and read receipts are small state updates that other clients listen to.
- A service worker (`firebase-messaging-sw.js`) handles push notifications, and `manifest.json` makes the app installable.

## Project Structure
```text
cloud-chat-app/
├── index.html                  # App markup
├── style.css                   # Styles and themes
├── script.js                   # Chat logic, presence, typing, read receipts
├── firebase.js                 # Firebase initialization (add your own config)
├── firebase-messaging-sw.js    # Service worker for push notifications
├── manifest.json               # PWA manifest
├── firebase.json               # Firebase Hosting config
└── 404.html
```

## Run It Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/pulagamsailaja/cloud-chat-app.git
   cd cloud-chat-app
   ```
2. Create a Firebase project at https://console.firebase.google.com. Enable **Authentication** (Google and GitHub providers), **Realtime Database**, and **Cloud Messaging**.
3. Open `firebase.js` and replace the placeholder values in `firebaseConfig` with your own project's web app config. Add the same config values to `firebase-messaging-sw.js` if it uses them.
4. Serve the folder over HTTP (ES modules and service workers do not work from `file://`):
   ```bash
   python -m http.server 8000
   ```
5. Open http://localhost:8000 in your browser.

## Deploy
```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

## Security Notes
- Firebase web config values are not secrets, but your **Realtime Database rules** must require authentication so only signed-in users can read and write data.
- Do not commit service account keys or private credentials.

## What I Learned
- Real-time data synchronization
- Event-driven application design
- Authentication and user session management
- Client-side performance optimization

## Author
Sailaja Pulagam · [LinkedIn](https://www.linkedin.com/in/sailaja-pulagam1407/) · [GitHub](https://github.com/pulagamsailaja)
