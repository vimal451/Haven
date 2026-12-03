# 🏝️ Haven

**Haven** is a resort & lodging platform built with **React** and **Firebase**.
It has two kinds of users: **guests** who browse and search resorts and lodgings, and **service providers** who list their own properties.

![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![MUI](https://img.shields.io/badge/Material%20UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)

---

## ✨ Features

- 🔐 **Sign up / sign in** with Firebase Authentication
- 👥 **Two roles:** guest and service provider, each with its own home screen
- 🔎 **Guest home:** explore and search resorts and lodgings
- 🏨 **Provider home:** add your resort or lodging
- 🎨 Clean UI with **Material UI** components and toast notifications

## 🗺️ Pages

| Route | Page |
|---|---|
| `/` | Redirects to sign in |
| `/signup` | Create an account and choose your role |
| `/signin` | Log in |
| `/userhome` | Guest home: explore and search stays |
| `/serviceproviderhome` | Provider home: add resorts and lodgings |

## 🧱 Tech stack

- **Front-end:** React, React Router, Material UI, Emotion, React Toastify
- **Back-end services:** Firebase (Authentication)
- **Tooling:** Create React App, npm

## 🚀 Getting started

**Prerequisites:** Node.js 18+ and npm.

```bash
git clone https://github.com/vimal451/Haven.git
cd Haven
npm install
npm start
```

The app opens at `http://localhost:3000`.

To use your own Firebase project, replace the values in `src/Components/config.js` with the config from your Firebase console (Project settings → Your apps).

## 📁 Project structure

```
src/
├── App.js                       # Routes
└── Components/
    ├── SignUp.js / SignUp.css   # Registration
    ├── SignIn.js                # Login
    ├── UserHome.js              # Guest dashboard
    ├── ServiceProviderHome.js   # Provider dashboard
    └── config.js                # Firebase setup
```

## 🛣️ Roadmap

- [ ] Save listings to Firestore
- [ ] Search and filter by location and price
- [ ] Property detail page with photos
- [ ] Booking requests

---

Built by [Vimal K Thomas](https://github.com/vimal451)
