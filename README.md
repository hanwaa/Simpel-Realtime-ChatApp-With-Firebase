# Simple Realtime Chat (Firebase)

A bare-bones real-time chat room in plain HTML and JavaScript, using the Firebase Realtime Database. Built in 2022 to learn how real-time listeners work. It is intentionally unstyled, so you can add your own CSS.

## Features

- Asks for your name when the page opens
- Sends messages to a shared room; everyone with the page open sees them instantly
- Delete your own messages (others see "This message has been deleted")

Messages are stored under `messages/` in the Realtime Database, and the page listens to `child_added` and `child_removed` events to update the chat.

## Tech stack

- HTML and vanilla JavaScript
- Firebase Realtime Database (JS SDK 7, loaded from the CDN)
- Firebase Hosting

## Getting started

1. Create a project in the [Firebase console](https://console.firebase.google.com/) and add a **Realtime Database**.
2. Register a web app in the project and copy its config object.
3. Paste the config into `public/index.js`:

   ```js
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     databaseURL: "...",
     projectId: "...",
     // ...
   };
   ```

4. Serve the `public/` folder, for example with the Firebase CLI:

   ```bash
   npm install -g firebase-tools
   firebase login
   firebase use --add        # pick your own project
   firebase serve            # or: firebase deploy
   ```

   Any static file server works too, such as `npx serve public`.

## Notes

- There is no authentication: names are typed in freely, and anyone with the link can read and write. Set Realtime Database security rules before sharing it publicly.
- `.firebaserc` points to the original project; replace it with your own (`firebase use --add` does this).

## Project structure

```
public/
├ index.html   chat list, message input and send button
└ index.js     Firebase setup, send / delete, real-time listeners
firebase.json  hosting config
```
