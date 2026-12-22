# HackerChat — Real-Time Browser Chat

A small browser chat application built with Express and Socket.IO. The server serves the static client files and relays chat events between connected browser sessions.

## Features in the current source

- Browser-based chat UI
- New user join event
- Connected-user notifications
- Broadcast of the in-memory user list
- Message broadcasting to other connected clients
- Disconnect notifications

## Stack

- Node.js
- Express 4
- Socket.IO 4
- HTML, CSS and JavaScript

## Run locally

```bash
git clone https://github.com/PRIYANSHUSINGH2003/RealChatApp.git
cd RealChatApp
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) (or the port printed by the server).

To run without auto-restart:

```bash
npm run serve
```

## Event flow

- Client emits `new-user-joined` with a display name.
- Server stores the name in an in-memory map keyed by Socket.IO socket ID.
- Server broadcasts `user-connected` and the current `user-list`.
- Client emits `message`; the server broadcasts it to other connected clients.
- On disconnect, the server emits `user-disconnected` and refreshes the user list.

## Current limitations

The current server stores users in memory only. Messages are not persisted, and the source does not implement account authentication, private rooms or message authorization. Treat this as a real-time learning project, not a production messaging service.

## Demo

The original README listed [chatapp-lctw.onrender.com](https://chatapp-lctw.onrender.com/); verify that the deployment is still active before sharing it.
