# StudyVoice

## What's built (v1 core loop)
- Scan a page → OCR via Claude vision → text shown + read aloud
- Tap-to-pause / resume reading, tracked sentence-by-sentence
- Explain / Repeat / Translate / Summarize commands on the current line
- Illiteracy-friendly home screen: icon-first, speaks its own instructions

## Not built yet (next steps)
- Auth (Firebase or custom JWT)
- Saving books to MongoDB after OCR (routes exist, not wired to frontend yet)
- Offline downloads (SQLite caching)
- Premium/subscription gating
- Voice-command interrupts (currently tap-based)

---

## 1. Run the backend locally

```
cd backend
cp .env.example .env
# fill in MONGODB_URI (from MongoDB Atlas, free tier) and ANTHROPIC_API_KEY
npm install
npm run dev
```

Should print `StudyVoice backend running on port 3000`. Visit `http://localhost:3000` — you should see a JSON health check response.

## 2. Run the frontend locally

```
cd frontend
npm install
npx expo start
```

Scan the QR code with Expo Go on your phone. **Important:** in `frontend/services/api.js`, `localhost` won't reach your computer from a physical phone — replace it with your computer's local IP (e.g. `http://192.168.1.50:3000`) while testing on-device.

---

## 3. Deploy the backend to Render

1. Push the `backend` folder to its own GitHub repo (root of that repo = root of `backend`, not the whole project).
2. On Render: **New → Web Service** → connect that repo.
3. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment:** Node
4. Add environment variables in Render's dashboard (Settings → Environment): `MONGODB_URI`, `ANTHROPIC_API_KEY`. Do NOT commit `.env` — it's gitignored.
5. Deploy. Once live, copy the Render URL (e.g. `https://studyvoice-backend.onrender.com`) into `frontend/services/api.js` as `API_BASE_URL`.

If the build fails, check Render's logs first — 90% of the time it's a missing env var or the start command pointing at the wrong file.

---

## 4. Build for app stores (EAS)

```
npm install -g eas-cli
cd frontend
eas login
eas build:configure
```

**Android:**
```
eas build --platform android --profile production
```
Produces a `.aab` file.

**iOS** (no Mac required — EAS builds in the cloud):
```
eas build --platform ios --profile production
```
You'll need an Apple Developer account ($99/yr) connected during this step.

---

## 5. Submit to Google Play Store

1. Create a Google Play Console account ($25 one-time): https://play.google.com/console
2. Create a new app → fill in store listing (title, description, screenshots, icon, privacy policy URL — required)
3. Upload the `.aab` from EAS under **Production → Create new release**
4. Complete Content rating questionnaire and Data safety form
5. Submit for review — usually approved within a few hours to 2 days

## 6. Submit to Apple App Store

1. Enroll in the Apple Developer Program ($99/yr): https://developer.apple.com/programs
2. Create the app in App Store Connect (App name, bundle ID must match `app.json`'s `bundleIdentifier`)
3. Submit the build:
   ```
   eas submit --platform ios
   ```
4. Fill in App Store listing (screenshots for each device size, description, privacy policy URL, age rating)
5. Submit for review — typically 1-3 days. Apple is strict about camera permission justification and any AI-generated content disclosure, so make sure your privacy policy mentions both.

---

## A note on illiteracy support
The home screen speaks its instructions on load and every button has a long-press "tell me what this does" fallback. As you build more screens, keep that pattern: **icon + short label + speakable on long-press**, and avoid multi-level text menus — a student who can't read shouldn't need to read to navigate.
