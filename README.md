# ChatApp

> A real-time chat app - pick a nickname and exchange messages live with everyone connected - built with Node.js, Express and Socket.IO.

![Node.js](https://img.shields.io/badge/Node.js-Express-339933)
![Socket.IO](https://img.shields.io/badge/Socket.IO-2.1.1-010101)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A minimal real-time chat: open the page, enter a nickname, and exchange messages live with everyone connected. Messages appear as bubbles, your own shown as "You", and everyone sees a notice when someone joins the chat.

## Features

- Nickname prompt on join ("please, enter Nikename:")
- Live messages to all connected users via Socket.IO
- "X has joined the chat !" notice
- Message bubbles, own messages shown as "You"
- Send by button or Enter, 1,000-character limit with an alert
- Line wrapping at 25 characters, consecutive messages grouped per sender

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Server | Express 4.16.3 |
| Real-time | Socket.IO 2.1.1 |
| Views | EJS 2.6.1 |
| Other | body-parser 1.18.3, express-session 1.15.6 (declared, unused) |

## Getting started

```bash
git clone https://github.com/MuhammadGamalHamam/ChatApp.git
cd ChatApp
npm install
node app.js
```

Then open `http://localhost:3000` in two browser windows and chat.

## Project structure

```
app.js            # Express + Socket.IO server (42 lines)
package.json      # Dependencies, no start script
views/index.ejs   # Chat page: nickname prompt, input, message bubbles
public/css/       # Stylesheet
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
