# Objects stubs

Five QML-only `ui_qml` apps that publish invented data into the shell's object store, for
[SHELL-OBJECTS-SPEC.md](../../docs/SHELL-OBJECTS-SPEC.md) §10 step 2 (issue #24). No backends:
the data is invented and progress is a timer.

| App | Display name | Publishes | Actions it answers |
|---|---|---|---|
| `objects_wallet` | Stub Wallet | 2 `account`, 5 `asset`, 6 `transaction` (2 `pending`, +10 % every 3 s until `done`), 2 `transaction` summaries; accounts, assets and summaries as current state | `view` (recorded) |
| `objects_chat` | Stub Chat | 6 `contact`, 3 `x.objects_chat.conversation` (both as current state), 12 `message` (3 outgoing) | `reply` with text (publishes an outgoing message and updates the conversation), `message` (recorded) |
| `objects_communities` | Stub Communities | 5 `community` (memberships, as current state), 8 `post` | `join` / `leave` (flip `joined`, ±1 member), `vote` (score +1), `like` (likes +1), all republished in place |
| `objects_news` | Stub News | 6 `news` (`url` as text only) | `open` only |
| `objects_explorer` | Stub Explorer | 5 `transaction` on `lez` | `view` (recorded) |

**Notifications** (`basecamp.notifications.post`, by the rules in Basecamp's
`docs/experiments/NOTIFICATIONS.md`): Stub Wallet tells you when each pending transfer is
confirmed (important, no action) and, 8 s after start, that a transfer to Juno failed (important,
**Retry**). Stub Chat tells you about a new message from Ada 4 s after start (important,
**Reply**); replying posts "You replied to …" under the same tag, which resolves it. The shared
helper is `notify(title, body, { important, action, level, tag })` in `common/StubApp.qml`.

`open` is answered `ok` by every app. Unknown actions answer `bad_request`; an action from any
requester other than the shell (`main_ui`) answers `failed`.

**Shared subjects.** Chat's contacts are `logos:pk:<64 hex>`. Explorer's counterparties are
Ada, Bram and Cleo, and two of Wallet's are Ada and Juno, with the same keys hardcoded, so a view
can count one person's objects across apps (§4, §6).

## Each app

- `metadata.json` declares `uses` `basecamp.objects.publish` and `basecamp.objects.retract`, and
  `provides` `objects.action` with `params` `key`, `action` (required) and `text` (optional).
- On start publishes its data; if any of it is refused, retries once after 2 s. Every answer is
  logged as `qml: [objects_<x>] …`.
- UI: objects in the store per type (and how many are current state), the last answer, the
  last action, and four buttons.
  objectNames, with `<app>` the app name (e.g. `objects_wallet`):
  - `<app>.root`, `<app>.total`, `<app>.count.<type>`, `<app>.lastAnswer`
  - `<app>.lastAction` (label), `<app>.floodReport` (label)
  - `<app>.flood` (Flood 1000), `<app>.floodPastCap` (Flood past the cap),
    `<app>.publish` (Publish again), `<app>.retractAll` (Retract all)
- **Flood 1000** tops the store up to the 500-object cap instead of pushing past it (past the cap
  the store evicts the oldest objects, which would delete the base data). It reports
  `published, held back (cap 500), refused by the store`. Flood objects are timed older than
  the base data, so any later overflow evicts them first.
- **Flood past the cap** is the test the cap exists for: 2000 events, timed newer than anything
  else the app published, sent at once in about 40 requests **without waiting for the rate
  limit**. The store still applies its own limits: it answers `failed` to the requests over 20
  in 10 s (about half), and evicts the app's oldest events past 500. Current state stays. It
  reports `taken, refused by the store, in N requests; it keeps 500 of 500, K of them current
  state`. On Stub Wallet the Wallet widget still shows every account and asset afterwards, and
  Transactions shows the newest flood events. Retract all, then Publish again, restores the base
  data.

**Current state.** An object published with `state: true` (spec §8) is something that stays true
(a balance, a membership, a contact) rather than an event. When the app is over 500, its oldest
events go and its current state stays; current state has its own cap of 50 per app, past which its
oldest goes. Stub Wallet (accounts, assets, summaries), Stub Communities (communities) and Stub
Chat (contacts, conversations) publish their current state this way; messages, posts,
transactions and news are events.

Client-side limits (`common/ObjectPublisher.qml`): at most 20 requests in any 10.5 s (publish and
retract both counted), at most 50 objects and 900 payload nodes per request (the intent bridge
refuses over 1000 nodes). The UI's counts mirror the store from its answers, including its
eviction rule (state over 50 first, then the oldest events past 500). Flood past the cap skips the
client-side rate limit; its requests still count, so anything queued after it waits.

## Shared code

`common/StubApp.qml` (frame, start/retry, flood, action routing, UI) and
`common/ObjectPublisher.qml` (queue, rate limit, batching, mirror) are the masters. `sync.sh`
copies them into each app **renamed** (`WalletStubApp.qml`, `WalletObjectPublisher.qml`, …):

- the plugin sandbox refuses QML imports from outside an app's own folder, so each app needs
  its own copy;
- on the shell-roles build (2026-10-24), two `ui_qml` apps that each ship a sibling file with
  the same name collide: the second app to load resolved `StubApp` to the first app's file, the
  sandbox blocked it, and the view failed with `Type StubApp unavailable`. Unique names avoid it.
  This looks like a host bug worth its own issue.

Edit `common/`, then run `./sync.sh` (and `./sync.sh --check` before committing).

## Icons

`gen-icons.py` draws each app's `icon.png`: a full-bleed 256x256 square, opaque to the corners,
with the app's letters. No rounding is baked in; the shell rounds every app tile when it draws
it (basecamp-experiments#40). Change a letter or colour in the script and rerun it;
`python3 gen-icons.py --check` fails on an icon with a transparent corner.

## Install into a profile

```
./sync.sh --install <profile>
```

copies each app folder to `<profile>/plugins/<app>/` (the same as `cp -a objects_wallet
<profile>/plugins/objects_wallet` for each). Install into a copy of a test profile, not a shared
one. Open an app headless with `backend.loadUiModule("objects_wallet")`.
