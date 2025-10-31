# Walkie‑Talkie PTT (iOS + Twilio Voice) — Starter

This starter gives you a **SwiftUI** app skeleton and a **token/floor** backend sketch to build a v1 “always‑connected push‑to‑talk” experience using **Twilio Programmable Voice**.

> Why no SDK binary in this zip?
Twilio distributes the iOS Voice SDK via **Swift Package Manager**. This is the recommended path and avoids bundling proprietary binaries here. Xcode will fetch the SDK in one step.

---

## 1) Create the iOS project (60–90 seconds)

1. Open **Xcode 16** (or newer) → *File → New → App*.
2. Product Name: **PTT**  • Interface: **SwiftUI**  • Language: **Swift**.
3. Quit the template editor and **replace** the generated files with the ones in `iOS/`:
   - Replace `PTTApp.swift` and `ContentView.swift` with the versions here.
   - Add `VoiceManager.swift` and `FloorService.swift` to the target.
4. Add **Background Modes** capability → check **Audio, AirPlay, and Picture in Picture**.
5. In **Info** add `Privacy — Microphone Usage Description` → “Push‑to‑talk audio.”

### Add the Twilio Voice SDK (Swift Package Manager)
- Xcode → *Project* → *Package Dependencies* → **+** → enter:
  `https://github.com/twilio/twilio-voice-ios`
- Choose product **TwilioVoice** (or **TwilioVoice-static**).

Documentation: Twilio Voice iOS SDK (SPM) citeturn0search0turn0search1turn0search2

---

## 2) Configure the token server (Twilio Functions)

These endpoints are sketched in `serverless/` and match the app’s defaults:

- `GET /token` → returns a **Twilio Access Token** (identity + Voice grant)
- `POST /floor/acquire` → body: `{ channelId, userId }` → returns `{ granted: true/false }`
- `POST /floor/release` → body: `{ channelId, userId }`

### Deploy quickly with Twilio Serverless
1. Install the Twilio CLI + Serverless plugin:
   ```bash
   npm i -g twilio-cli
   twilio plugins:install @twilio-labs/plugin-serverless
   ```
2. From `serverless/`, run:
   ```bash
   twilio serverless:deploy --env .env --service-name ptt-demo
   ```

Set environment variables in `.env`:
```
ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
API_KEY=SKxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
API_SECRET=your_api_secret
TWIML_APP_SID=APxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
SYNC_SERVICE_SID=default  # optional if you use Sync for floor
```

> The Twilio Voice iOS SDK requires **Access Tokens** (not capability tokens). citeturn0search14

---

## 3) App configuration values

In `VoiceManager.swift`, set:
```swift
let TOKEN_URL = URL(string: "https://YOUR-FUNCTIONS-URL/token")!
let CHANNEL_ID = "ops-uk"
```

---

## 4) How PTT works here

- App connects once to a **Conference** (via your TwiML App).
- Press & hold → calls `/floor/acquire`. If granted, we set `call.isMuted = false` during the hold; on release we set `isMuted = true` and `/floor/release`.
- If another user holds the floor, you’ll get haptics + “Busy” toast.

---

## 5) Next steps / ideas
- Add **talk‑permit** and **busy** tones.
- Add **region selection** closest to users to shave latency.
- Add **server‑enforced mute** via the Participants API (optional).

Changelog reference: the SDK ships via SPM and targets iOS 12+. citeturn0search4turn0search8
