# X0 on the Apple Watch

The watch app for X0 Bot: a native SwiftUI companion to the iPhone app, kept as simple as a watch should be. Nothing is
typed on the wrist.

| Page | What it does | Server route (all already there for the phone) |
|------|--------------|------------------------------------------------|
| **Talk** | Hands free: start it once (tap Blip, Double Tap, or "Hey Siri, talk to X0"), then talk. It sends when you stop, X0 answers aloud in your X0 voice, and Blip listens again. "Hey Siri, ask X0" works without opening the app | `POST /v1/transcribe-clean`, `POST /v1/ask` (the front door), `POST /v1/speak` |
| **Now** | Updates with as few words as possible: a bot that needs you (its face, its question, the answers), the job under way (face and stage bar), what finished (face and check), every bot as its face with its mark | `GET /v1/shell/glance?v=2`, `POST /v1/widgets/act` |
| Notifications | X0's own, from the iPhone, with their buttons (Reply by voice, Done, Yes / No) | none here: watchOS shows the iPhone's, and the iPhone app answers the buttons in the background |
| Complication | Questions waiting, or bots working, with the lock-safe line | none: it reads what the app last wrote |

## The look

X0's own, the same as the iPhone's X0 widget and Bots at work Live Activity (TAILZU-FRONTEND `app/targets/widgets`): ink on
black, the widget's dark palette, a bot's colour only where it means that bot (its face, its working dot, its stage bar),
the suggested answer as the one filled pill, "● NEEDS YOU · CODE BOT", Blip on Talk as the desktop's Ask has him now: the whole of
him on the floor, in the catalog's moves for each part of a conversation, growing biggest while he listens, his neck now and then
far too long; no words on Talk unless the person must act, and the bots' faces from the widget's own
art (`watch/Assets.xcassets`, copied from `app/targets/widgets/Assets.xcassets`). `watch/Theme.swift` holds it.

## Accessibility

Text follows the watch's text size (`x0Font`, scaled like SwiftUI's own styles); with Reduce Motion on, Blip holds still and
only changes pose; Blip can be pressed with Double Tap; Siri starts a conversation, or asks X0 without the app.

## Layout

```
watch/          the watch app (an @bacons/apple-targets "watch" target)
  X0WatchApp.swift   the app: Talk and Now, or "Open X0 on your iPhone" until it is signed in
  PhoneLink.swift    WatchConnectivity: the sign-in the iPhone app hands over
  Session.swift      the watch's own Supabase session, made from its key; every server call goes through it
  API.swift          the server calls and their shapes
  TalkView.swift     the hands-free conversation: listens, sends on quiet, reads the answer aloud, listens again
  Intents.swift      Siri: "Talk to X0" and "Ask X0"
  BlipView.swift     Blip as the desktop's Ask has him (blip.js walkerFigure, dithered; body.js's choreography)
  NowView.swift      the updates
  Info.plist         the microphone's reason, as the person is asked
  Face.swift         what the complication shows, written to the App Group after each glance
  Store.swift        the Keychain
  Theme.swift        X0's palette, bot colours, faces, pills and marks
  Assets.xcassets    the bots' faces, and Blip's head for the sign-in screen
complication/   the complication (a "watch-widget" target, embedded in the watch app)
```

## How it signs in

1. The iPhone app, signed in, sees a paired watch with X0 on it and asks the server once for a key for it
   (`POST /v1/auth/desktop/key`, named "Apple Watch"). TAILZU-FRONTEND `app/src/watch/watchLink.ts`.
2. It hands the watch `{ api, supabaseUrl, anonKey, key, lang }` as WatchConnectivity's application context
   (`app/modules/tulmi-bridge/ios/WatchLink.swift`). watchOS delivers it even while the watch app is closed.
3. The watch trades the key for a one-time sign-in (`POST /v1/auth/desktop/resume`) and redeems it at Supabase's
   `/auth/v1/verify`: a session of the watch's own. It renews it with its own refresh token; when Supabase refuses that for
   good, it trades the key again.
4. Signing out on the phone removes the key on the server (`/v1/auth/desktop/forget`) and tells the watch, which forgets
   everything. If the server no longer knows the key (account suspended or deleted), the watch says so to the phone, which
   makes a new one the next time it is open and signed in.

The key signs nothing in by itself, and only its hash is on the server (TAILZU-BACKEND `tulmi/src/auth/deviceTokens.ts`).

## Building it

The watch app has to ride inside the iPhone app to be its companion, so it is built there. From a TAILZU-FRONTEND checkout
beside this one:

```bash
node tools/watch-sync.mjs ../TAILZU-I-WATCH
```

That copies `watch/` and `complication/` into `app/targets/watch` and `app/targets/watch-complication`. Commit the copies
there; `npx expo prebuild` (or an EAS build) then adds both targets to the iPhone app's Xcode project. Bundle ids:
`com.tulmi.app.watchkitapp` and `com.tulmi.app.watchkitapp.complication`. Needs watchOS 10.
