# X0 on the Apple Watch

The watch app for X0 Bot: a native SwiftUI companion to the iPhone app. Three pages, scrolled with the crown, and a
complication:

| Page      | What it does | Server route (all already there for the phone) |
|-----------|--------------|------------------------------------------------|
| **Now**   | What needs you, answered with a tap; what the bots are doing; what finished | `GET /v1/shell/glance?v=2`, `POST /v1/widgets/act` |
| **Ask**   | Say it (dictation, Scribble or keys), then **Ask** (X0 answers) or **Write** (your words in your own voice, sent from the watch's share sheet) | `POST /v1/ask` (front door), `POST /v1/refine` |
| **Moves** | What your fitness bots counted: steps, workouts, last night's sleep | `GET /v1/bots`, `GET /v1/bots/:slug/health/moves` |
| Complication | Questions waiting, or bots working, with the lock-safe line | none: it reads what the app last wrote |

The watch reads no health itself. Apple Watch already puts steps and workouts in the iPhone's Apple Health, and the iPhone
app already sends them to the bots you turned Health on for. A second copy from the watch would be refused (one source per
bot, one row per day).

## The look

X0's own, the same as the iPhone's X0 widget and Bots at work Live Activity (TAILZU-FRONTEND `app/targets/widgets`): ink on
black, the widget's dark palette, a bot's colour only where it means that bot (its face, its working dot, its stage bar),
the suggested answer as the one filled pill, "● NEEDS YOU · CODE BOT", and the bots' faces and Blip from the widget's own
art (`watch/Assets.xcassets`, copied from `app/targets/widgets/Assets.xcassets`). `watch/Theme.swift` holds it.

## Layout

```
watch/          the watch app (an @bacons/apple-targets "watch" target)
  X0WatchApp.swift   the app: the three pages, or "Open X0 on your iPhone" until it is signed in
  PhoneLink.swift    WatchConnectivity: the sign-in the iPhone app hands over
  Session.swift      the watch's own Supabase session, made from its key; every server call goes through it
  API.swift          the server calls and their shapes
  NowView.swift, AskView.swift, MovesView.swift
  Face.swift         what the complication shows, written to the App Group after each glance
  Store.swift        the Keychain
  Theme.swift        X0's palette, bot colours, faces, pills and marks
  Assets.xcassets    the bots' faces and Blip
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
