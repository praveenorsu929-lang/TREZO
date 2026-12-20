# Trezo

Trezo is a secure e-commerce and package-delivery web app. Users register, browse products, fill a cart and place orders. Each order gets a one-time delivery OTP that the recipient uses to confirm the handover.

Built as a B.Tech (Computer Science and Business Systems) major project at Vignana Bharathi Institute of Technology, May 2025.

**Team:** A Uday Sai, B Arun Kumar, O Praveen Kumar, S Arun Kumar
**Guide:** K Keerthana, Assistant Professor, Dept. of CSBS

## Features

- Email/password signup and login with Firebase Authentication, plus password reset
- Strong-password check on signup (special character, capital, digit, small letter)
- Product listing with search, product detail page and recommendations
- Shopping cart with quantity controls (kept in `localStorage`)
- Checkout with shipping address and payment method, saved as an order in Firestore
- Order history with live updates and a per-order delivery OTP
- Editable user profile
- Animated page transitions (Framer Motion) and a responsive dark UI

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 (Create React App), React Router 6 |
| Styling | CSS, Poppins font |
| Animation / icons | Framer Motion, React Icons |
| Backend | Firebase Authentication, Cloud Firestore |
| Hosting | Firebase Hosting |

## Project structure

```
trezo/
├── public/index.html
├── src/
│   ├── index.js
│   ├── App.js                  # routes, auth state, page transitions
│   ├── App.css                 # styles
│   ├── components/
│   │   ├── CartContext.js
│   │   ├── Navbar.js
│   │   ├── Login.js / Signup.js
│   │   ├── HomePage.js / ProductList.js / ProductPage.js
│   │   ├── CartPage.js / OrdersPage.js / ProfilePage.js
│   ├── data/products.js        # product catalogue
│   └── services/firebaseConfig.js
├── firebase.json
├── firestore.rules
├── .env.example
└── package.json
```

## Getting started

### 1. Prerequisites
- Node.js 18 or newer
- A Firebase project (free Spark plan is enough)

### 2. Set up Firebase
1. Go to the [Firebase Console](https://console.firebase.google.com) and create a project.
2. **Authentication** > Sign-in method > enable **Email/Password**.
3. **Firestore Database** > create a database.
4. **Project settings** > Your apps > add a **Web app** and copy its config values.

### 3. Install and configure
```bash
git clone https://github.com/<your-username>/trezo.git
cd trezo
npm install
cp .env.example .env     # then paste your Firebase values into .env
```

### 4. Add product images
Place the product images in `public/images/` using the file names listed in `src/data/products.js` (for example `dell-alienware.png`), or edit those paths.

### 5. Run
```bash
npm start
```
Open http://localhost:3000.

## Deploy to Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase use --add          # choose your project
npm run build
firebase deploy             # deploys hosting and firestore rules
```

## Firestore data model

- `users/{uid}`: `email`, `name`, `phone`, `address`, `paymentMethod`, `createdAt`
- `orders/{id}`: `userId`, `orderId`, `items[]`, `total`, `address`, `paymentMethod`, `estimatedDelivery`, `otp`, `status`, `createdAt`

`firestore.rules` lets each signed-in user read and write only their own profile and orders.

## Notes

- This is an academic demo. Payment methods are recorded but no real payment gateway is connected.
- The delivery OTP is stored and shown in the order details for demonstration. A production system should generate and verify OTPs in a Cloud Function and send them by SMS or email, storing only a hash.
- Never commit your `.env` file. It is already listed in `.gitignore`.

## Future scope

Real payment gateway, SMS/email OTP delivery through Cloud Functions, delivery-agent app with randomized-code address unlock, live GPS tracking.
