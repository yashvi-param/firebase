# Firebase Configuration (Vite)

This project uses **Firebase** for authentication (Google Sign-In) and **Firestore** as the database. Firebase is initialized using environment variables via **Vite**.

---

## 📦 Dependencies

Make sure Firebase is installed:

```bash
npm install firebase
```

---

## 🔐 Environment Variables

Create a `.env` file in the root of your project and add the following variables:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTHDOMAIN=your_auth_domain
VITE_FIREBASE_PROJECTID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

⚠️ **Important:**

* All variables must start with `VITE_` to be accessible in a Vite project.
* Never commit your `.env` file to version control.

---

## 🚀 Firebase Setup

The Firebase app is initialized in a single configuration file:

```js
import { initializeApp } from "firebase/app";
import { getAuth, GoogleAuthProvider } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTHDOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECTID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
};

const app = initializeApp(firebaseConfig);

export const auth = getAuth(app);
export const googleProvider = new GoogleAuthProvider();
export const db = getFirestore(app);
```

---

## 🔑 Features Enabled

* **Firebase Authentication**

  * Google Sign-In via `GoogleAut
