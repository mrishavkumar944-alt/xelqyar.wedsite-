XELQYRA — ADMIN PANEL + LIVE PRODUCT CATALOGUE
Premium navy & gold | Firebase (not Supabase) | GitHub Pages compatible

WHAT THIS PACKAGE DOES
- admin.html: password login, add/edit/delete products, set available/unavailable, publish/draft.
- index.html: reads published + available products from the same Firestore database.
- firebase-config.js: Firebase web config, authorised admin UID, WhatsApp business number.
- firestore.rules: database access control.
- assets/xelqyra-logo.png: XELQYRA logo.

IMPORTANT BEFORE STARTING
You are 16.5. Ask a parent/guardian who genuinely agrees to be the legal business/account owner to create and manage the Firebase project and admin login. Do not enter false age details or use someone else's account without permission. The adult must control the account, supplier/business obligations and customer payments. Firebase free Spark has usage limits and no uptime guarantee; this is not a guaranteed production service.
No Supabase. No payment gateway. No image uploads in this package: product image must be a public HTTPS image URL. Do not add unverified products, prices, stock or delivery promises.

STEP 1 — CREATE FIREBASE PROJECT (adult account owner)
1. Open https://console.firebase.google.com/
2. Create project named XELQYRA. Stay on Spark/free plan; do not add billing for this setup.
3. In Project settings > General > Your apps, add a Web app.
4. Copy the Firebase config values: apiKey, authDomain, projectId, appId.
5. Open firebase-config.js and replace the four PASTE_ values. Keep the quotation marks.

STEP 2 — ENABLE ADMIN LOGIN
1. Firebase Console > Build > Authentication > Get started.
2. Sign-in method > Email/Password > Enable.
3. Authentication > Users > Add user. Adult creates the admin email and strong password privately.
4. Copy that user's UID.
5. In firebase-config.js replace PASTE_ADMIN_USER_UID with that exact UID.
6. Never put the password or service-account/private key in any website file.

STEP 3 — CREATE DATABASE + RULES
1. Build > Firestore Database > Create database > Production mode.
2. Select a region close to customers, such as Mumbai (asia-south1) if offered. Region cannot easily be changed later.
3. Open Firestore > Rules.
4. Paste the entire contents of firestore.rules.
5. Replace PASTE_ADMIN_USER_UID in the rules with the same UID from Step 2.
6. Click Publish.

STEP 4 — SET WHATSAPP NUMBER
In firebase-config.js replace REPLACE_WITH_BUSINESS_NUMBER with the adult-managed business WhatsApp number, digits only: 91 + 10 digits. Example format: 919876543210. Do not use this example as a real number.

STEP 5 — UPLOAD TO YOUR EXISTING GITHUB REPOSITORY
Open the existing xelqyra-website repository. Upload/replace:
- index.html (replace existing)
- admin.html (new)
- firebase-config.js (new)
- assets/xelqyra-logo.png (ensure logo exists in assets folder)
- firestore.rules and this README are setup reference files; firestore.rules is pasted into Firebase Console, not used by GitHub Pages.
You may leave old styles.css, script.js, products.js and config.js in the repository; the new index.html does not use them.
Commit the changes. Wait for GitHub Pages to redeploy.

STEP 6 — OPEN ADMIN
Your admin link will be:
https://mrishavkumar944-alt.github.io/xelqyar.wedsite-/admin.html
Use the admin email/password created by the adult in Firebase Authentication.

ADD A PRODUCT
1. Sign in to admin.html.
2. Enter product name, verified selling price, category, public HTTPS image URL and honest description.
3. Leave Publish unchecked until the supplier, stock, final customer price, shipping, returns and fulfilment are confirmed.
4. Tick Available and Publish only when the adult business operator approves the listing.
5. Save product. It will appear on the customer website after refresh.
6. Edit/Delete buttons manage existing products.

SECURITY & LIMITATIONS
- Firestore rules protect writes. Do not change them to allow read/write for everyone.
- Only the UID added to both firebase-config.js and firestore.rules is authorised.
- Firebase web apiKey is public client configuration; it is not a secret. Security comes from Authentication and Firestore Rules.
- Never upload passwords, private keys, service account JSON or customer personal data to GitHub.
- Product images must be public HTTPS URLs. This package does not upload images or store orders.
- WhatsApp button opens a prefilled enquiry. It does not confirm an order or take payment.
- Free tier has quotas; monitor Firebase usage. No zero-cost service can promise unlimited traffic or guaranteed uptime.

TROUBLESHOOTING
- Invalid API key / app: check Firebase config was copied exactly.
- Login failed: confirm Email/Password is enabled and adult-created user exists.
- Not authorised: check the UID is identical in firebase-config.js and firestore.rules.
- Permission denied: publish firestore.rules and verify the UID.
- Product not visible: status must be published and available must be true; refresh the storefront.
- Image broken: use a public HTTPS image URL.
