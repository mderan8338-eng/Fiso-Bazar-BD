# Fiso Bazar BD

Vite + React shop with Firebase Auth (email/password), Firestore (shared live products), and a Liquid Glass UI.

## 1. Firebase setup (one time)

1. Go to https://console.firebase.google.com and create a project.
2. **Authentication** → Sign-in method → enable **Email/Password**.
3. **Firestore Database** → Create database (production mode).
4. **Firestore** → Rules → paste the contents of `firestore.rules` → Publish.
5. **Project settings** → Your apps → Add a Web app → copy the config values.

## 2. Local setup

```bash
cp .env.example .env        # then paste your Firebase config values into .env
npm install
npm run dev                 # open the URL it prints
```

## 3. Create the admin account securely

The admin password is never stored in the code or the repository. Set it through Firebase:

1. Open the app and click **Sign Up** with `mderan8338@gmail.com` and your chosen password.
2. Open the verification email Firebase sends and click the link. The admin tab only appears after verification, and Firestore rules enforce the same check.
3. Sign in. The **Add** tab now appears for this account only.

Alternative: Firebase Console → Authentication → Users → Add user, then verify the email the same way.

**Important:** the password you typed in the chat is now visible in that conversation. Please change it to a new one (Firebase Console → Authentication → Users, or sign in and reset it), and use only the new one.

## 4. Using the admin panel

- **Add** tab: publish a product (name, price in ৳, category, image URL, description).
- Use **Edit** or **Delete** in "Manage products". Changes appear on every customer's screen in real time, with no refresh.

## 5. Deploy

```bash
npm run build               # output in /dist
```

Upload `dist/` to Firebase Hosting, Netlify, or Vercel. Add the same `.env` values as environment variables in the host.

## Notes

- Products are shared across all accounts through Firestore. Customers can read products; only the admin can write them.
- Each user's WhatsApp number is saved in `users/{uid}`. Users can read and write only their own profile.
- Messages tab is a placeholder for now.
- Product images are entered as URLs. Direct image upload would need Firebase Storage.
