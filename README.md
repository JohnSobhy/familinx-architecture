# Familinx: architecture of an offline-first family app

**Familinx is a family hub for shared lists and a family budget. I built it solo, and it has been live on [Google Play](https://play.google.com/store/apps/details?id=app.familinx) since October 2026.** One Kotlin codebase covers Android and iOS. The Android app is released; the iOS app builds, runs and syncs on the simulator, and its App Store release is still to come.

The code is private. This page explains how it's put together and why.

## What shaped it

- **Bad signal.** Families use shopping lists inside supermarkets, so everyday actions have to work offline.
- **One developer.** Anything that can be written once, for both platforms, should be.
- **Almost no budget.** The backend had to start on a free tier.
- **Two languages.** English and Arabic, including full right-to-left layouts, on phones and tablets.

## The system

```mermaid
flowchart TD
    A["Android app"] --> S
    I["iOS app"] --> S
    subgraph S["Supabase"]
        AU["Auth"]
        F["Edge Functions"] --> P[("Postgres")]
    end
    F --> FCM["FCM<br/>push notifications"]
    RC["RevenueCat<br/>purchases"] --> F
    AU --> R["Resend<br/>sign-in emails"]
```

The apps never touch the database tables directly. Data goes through server functions, which decide what each person may read and change.

## The app

```mermaid
flowchart TD
    A["androidApp"] --> C["composeApp<br/>navigation, Home, DI"]
    I["iosApp"] --> C
    C --> F["feature modules<br/>lists, budget, family, auth, ..."]
    F --> K["core<br/>design system, session, errors"]
    F --> D["core:database<br/>Room"]
    F --> N["core:network<br/>Ktor"]
    F --> Y["core:sync<br/>queue, push, pull"]
```

Each feature is its own Gradle module with data, domain and presentation layers. Screens use MVI: one state object in, user actions out.

## Key decisions

### 1. The UI reads only the local database

- **Context:** the app is used where the signal is weak, and a spinner on every tick of a shopping list would make it unusable.
- **Decision:** every write goes to Room first and syncs in the background. The UI only ever reads Room.
- **Why this and not a network-first app with a cache:** a cache only lets you *read* old data offline. Familinx is built around what people type in, so adding an item or logging a purchase has to work fully without a connection. With one source of truth, the app behaves the same online and offline.
- **What it cost:** the app can look fine while it's behind the rest of the family, because offline it can't know what the others changed. It also means owning a sync engine, which was the hardest part to build and debug.

### 2. Plain HTTP with Ktor instead of a Supabase SDK

- **Context:** the app needs Supabase for sign-in and data, and a Kotlin SDK would have been the quick route.
- **Decision:** call Supabase over plain HTTP through one shared Ktor client.
- **Why:** almost all family data goes through my own server functions, not direct table access, so an SDK would mainly have helped with sign-in. Ktor was already the app's network client, so everything goes through one client I know how to maintain.
- **What it cost:** I own the whole sign-in session: the sign-up, password, Google and email-code calls, storing tokens safely on each platform, refreshing them (from one place, behind a lock, because each refresh token works only once), and turning server errors into messages.

### 3. The server checks every permission again

- **Context:** parents and members see different things. The app hides what you can't use, but an app can be modified or bypassed.
- **Decision:** the server functions check each operation again before applying it. The checks in the app are only there for a good experience.
- **Why in the functions, and not only as database rules:** hiding a button protects nobody from a request sent outside the app. The functions are the one path to the data, so the rules sit where every request has to pass.
- **What it cost:** every rule has to be written on the server as well as in the app. If one check is forgotten, someone could reach data that isn't theirs.

### 4. Conflicts are settled by what the phone had seen, not by clocks

- **Context:** two people can edit the same item while one of them is offline.
- **Decision:** an edit carries the version of the row it was based on. That version is a stamp set by the server, never by the phone. If the row has changed since then, the server refuses the edit and the phone picks up the newer version.
- **Why not "latest timestamp wins":** suppose I edit an item offline on Monday, someone else in the family edits it on Tuesday, and my phone reconnects on Wednesday. If arrival time decides, my older edit erases the newer one. If the phones' own clocks decide, the phone with the wrong clock can win. Asking "had you seen the current version?" avoids both.
- **What it cost:** the refused edit is lost, even if the two people changed different things about the item. The app tells the user that someone else's version was kept.

## The life of one write

```mermaid
sequenceDiagram
    participant UI
    participant Room as Room (phone A)
    participant Server
    participant B as Phone B
    UI->>Room: 1. Save the change, marked pending
    Room-->>UI: 2. The screen updates at once
    Room->>Server: 3. The sync queue pushes it
    Server-->>B: 4. A push message says "something changed"
    B->>Server: 5. Phone B pulls the changes
```

A deeper look at the sync engine is coming. I'm going to build one by hand in [NoteTopia](https://github.com/JohnSobhy/NoteTopia), in public.

## Testing

More than 900 Kotlin tests cover ViewModels, repositories, the database and sync, with screenshot tests for the UI. A smaller set covers the backend. CI runs them on Android and iOS targets. AI agents wrote them under my direction, and studying the test strategy layer by layer, in NoteTopia, is part of what I'm doing next.

## How I work with AI agents

Agents wrote most of the code. I made the product and architecture decisions, set the project rules they follow, and worked docs-first: a written spec and plan come before the code.

## What I'd do differently

- **Test with two offline phones from the start.** My design had a rule for conflicts, but the first version of the code didn't apply it: a late offline edit could erase a newer one. It was fixed before launch. A test with two phones editing the same item would have caught it much earlier.
- **Add a separate test backend before the app grows.** One environment was a fair trade for a new app built by one person. It stops being one once many families depend on it.
