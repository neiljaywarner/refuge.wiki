# ⚖️ Backend Evaluation: Serverpod + Firebase vs. Appwrite (`appwrite.io`)

*Last Updated: October 18, 2026 (`2026-10-18T19:55:00-05:00`)*
*Canonical Repo Document: [`docs/migrate_to_appwrite.md`](https://github.com/neiljaywarner/refuge/blob/main/docs/migrate_to_appwrite.md)*

---

## 🎯 Executive Summary & Likelihood Grades

Our primary mission is **37signals "Getting Real"**: ship a rock-solid, calm, impressive **Belong on the Spectrum** community app in time for the **October 24–31, 2026 Circle.so transition window** without getting bogged down in premature backend rewrites.

At the same time, we want our long-term architecture (`v1.0+`) to have:
1. **$0/month recurring hosting cost** (saving even the $5/month starter tier where possible),
2. **Turnkey 1-Tap Google & Apple OAuth Sign-In**,
3. **Seamless Firebase Cloud Messaging (FCM) Push Notifications & Firebase Analytics coexistence**, and
4. **Zero-boilerplate Realtime subscriptions** for live posts, comments, and direct messages.

### 📊 Migration Likelihood Estimates

| Timing Window | Estimated Likelihood | Grade | Rationale ("Getting Real" Assessment) |
| :--- | :---: | :---: | :--- |
| **Before `v0.8.0-alpha` / During Oct 24–31 Circle Cutover** | **15%** | 🔴 **Do Not Do Too Soon** | Switching backends *before* our October 24 preview launch violates **37signals "Getting Real"**. Right now, our repository pattern (`PostRepository` + Firebase Analytics/Remote Config + Stage 1 Auth) lets us ship an impressive, working app tonight with zero backend migration risk. |
| **Right Before `v1.0` (Between `v0.9.5` and `v1.0.0` Store Launch)** | **65%** | 🟡 **Viable Option** | If we want 1-Tap Google & Apple Sign-In + Realtime Direct Messages wired via Appwrite's built-in OAuth2 & Realtime APIs right before submitting to Apple App Store / Google Play, our clean repository interfaces allow a 1-day adapter swap. |
| **Right After `v1.0` (`v1.0.1` / `v1.1` Consolidation)** | **85% (Recommended)** | 🟢 **Sweet Spot (`A grade`)** | **Highest wisdom score.** By shipping the October 24–31 Circle replacement first, welcoming all Belong members safely, and then swapping the data/auth repository implementation to **Appwrite Cloud (Free Tier: $0/mo up to 75,000 MAU)** right after `1.0`, we get the best of both worlds: **instant delivery tonight + $0/month long-term operations**. |

---

## 🔍 Head-to-Head Comparison for Belong on the Spectrum

| Capability | Current MVP Stack (Serverpod + Firebase) | Appwrite Cloud (`appwrite.io`) + Firebase Analytics/FCM | Winner for `v1.0+` |
| :--- | :--- | :--- | :--- |
| **Monthly Hosting Cost** | ~$5/month (Serverpod Cloud mini instance) + $0 Firebase Spark tier | **$0/month** on Appwrite Cloud Free Tier (includes 75,000 monthly active users, 2GB DB, 5GB storage, Realtime) | 🏆 **Appwrite ($0/mo)** |
| **Stage 1 Email/Password Auth** | Built-in (`serverpod_auth` / `firebase_auth`) | Built-in (`Account.createEmailPasswordSession`) | 🤝 **Tie** |
| **Stage 2 Google & Apple Sign-In** | Requires custom OAuth client configuration per provider in Serverpod | **Turnkey 1-click OAuth2 toggle** in Appwrite Console (`Account.createOAuth2Session(provider: OAuthProvider.google / apple)`) | 🏆 **Appwrite** |
| **Realtime Feed & Direct Messages** | Requires custom Serverpod streaming endpoints | **Zero-code Realtime channels** (`realtime.subscribe(['databases.belong.collections.posts.documents'])`) | 🏆 **Appwrite** |
| **Push Notifications (FCM)** | Native via `firebase_messaging` | Appwrite Messaging **natively integrates with FCM & APNs** while coexisting 100% cleanly with `firebase_analytics` and `firebase_remote_config` | 🤝 **Seamless Together** |
| **Product Analytics & Remote Config** | **Firebase Analytics + Firebase Remote Config** (already installed in Issue `#20`) | Keep **Firebase Analytics + Remote Config** alongside Appwrite DB/Auth! | 🏆 **Hybrid (Appwrite + Firebase)** |

---

## 🛠️ How We Keep Migration Effort Under 4 Hours (Repository Pattern)

Because we follow **CodeWithAndrea's Feature-First Layered Architecture** (ADR-0002):
- UI widgets (`HookConsumerWidget`) **never** call Serverpod or Appwrite directly.
- They read/write through clean domain repositories (`PostRepository`, `AuthRepository`, `MemberProfileRepository`, `FeedbackRepository`).
- When we flip the switch to Appwrite (`AppwritePostRepository`, `AppwriteAuthRepository`), **zero UI screens or widget tests need to be rewritten**.
