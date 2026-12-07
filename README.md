<div align="center">

# ⚡ Zuno AI

**Turn a selfie into a masterpiece.** Pick a style from a curated gallery, upload your photo, and Zuno AI generates a new image in that style in seconds.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Edge%20Functions-3ECF8E?logo=supabase&logoColor=white)
![Riverpod](https://img.shields.io/badge/State-Riverpod-5C6BC0)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)

![Zuno AI screens](docs/screenshots/banner.jpg)

</div>

## About

Zuno AI is a production-ready AI photo app built with Flutter. Users browse a gallery of style "blueprints" (Cinematic, Oil Painting, 3D Render, Islamic, Couple, Birthday and more), upload one or two reference photos, and get an AI-generated image back. The prompt behind each style stays secret on the server, so the style catalogue can't be copied.

The app runs on a coin economy: users earn coins from a signup bonus, daily streaks, referrals and rewarded ads, or subscribe to **Zuno Premium** for bigger daily coin drops, no ads and Pro styles. Everything that touches coins or money is decided server-side in Supabase Edge Functions, never in the client.

The styles, users, support tickets and coin settings are managed from the companion **[Zuno AI Admin](https://github.com/Zunairshaikh19/zunoai_admin)** web panel.

## Screenshots

| Onboarding | Explore gallery | Style blueprint |
|:---:|:---:|:---:|
| <img src="docs/screenshots/onboarding.jpg" width="240"> | <img src="docs/screenshots/home.jpg" width="240"> | <img src="docs/screenshots/detail.jpg" width="240"> |
| **Create masterpiece** | **My masterpieces** | **Saved styles** |
| <img src="docs/screenshots/upload.png" width="240"> | <img src="docs/screenshots/history.jpg" width="240"> | <img src="docs/screenshots/saved.jpg" width="240"> |
| **Zuno Vault (coins)** | **Profile & referrals** | **Notifications** |
| <img src="docs/screenshots/coins.png" width="240"> | <img src="docs/screenshots/profile.png" width="240"> | <img src="docs/screenshots/notifications.png" width="240"> |

> Screenshots use demo data. Gallery thumbnails are sample AI-generated artwork, not the live catalogue.

## Features

**Create**
- Curated style gallery with category filters, staggered grid and pull-to-refresh
- Gender-aware gallery (male / female / unisex) and two-photo **Couple** styles
- One-tap generation from a reference photo, with result preview, save to gallery and share
- "My Masterpieces" history with watermark removal per image
- Bookmark styles to a Saved list (stored locally)

**Earn and pay**
- Coin economy: signup bonus, daily bonus, login streaks, referral codes, rewarded ads
- Zuno Premium subscriptions (monthly / yearly) through Google Play Billing, verified on the server
- AdMob rewarded, interstitial and native ads with server-side verification (SSV)
- Economy values (costs, rewards, limits) are live-configurable from Firestore, no app update needed

**Account and engagement**
- Email/password and Google sign-in, with guest browsing before sign-up
- Push notifications (FCM) and an in-app notification inbox with coin rewards
- In-app support chat with image attachments
- Profile with avatar, display name, referral progress and account deletion
- Content reporting, privacy policy and terms screens

**Security**
- Secret prompts live in a separate admin-only collection; the client only ever sends a prompt id
- Atomic coin charge and automatic refund on failed generations
- Firestore security rules block the client from writing coins, premium or streak fields
- Firebase App Check (Play Integrity) and burst-request protection on the backend

## Tech stack

| Layer | Tools |
|---|---|
| App | Flutter, Dart 3, Riverpod, cached_network_image, flutter_staggered_grid_view, shimmer |
| Auth & data | Firebase Auth, Cloud Firestore, Firebase Storage, App Check |
| Messaging & analytics | Firebase Cloud Messaging, flutter_local_notifications, Firebase Analytics |
| Backend | Supabase Edge Functions (Deno, TypeScript) |
| AI | OpenRouter image models (default: Gemini Flash Image), model selectable from the admin panel |
| Image hosting | Cloudflare R2 / ImgBB |
| Monetisation | Google Play Billing (`in_app_purchase`), Google Mobile Ads |

## Architecture

```
lib/
├── core/            theme, shared widgets, utils (watermark, streaks, rewarded flow)
├── features/        one folder per feature, each with a presentation/ layer
│   ├── auth/            onboarding, login, signup, forgot password, blocked
│   ├── dashboard/       explore gallery, categories, streak banner, native ads
│   ├── detail/          style blueprint screen
│   ├── generation/      upload + generate, history
│   ├── monetization/    paywall, coin store
│   ├── notifications/   inbox, support chat
│   ├── profile/  saved/  legal/
├── models/          ImagePrompt, UserModel, HistoryItem, EconomyConfig, ...
├── providers/       Riverpod providers (user, economy, purchases, saved prompts)
└── services/        Firebase, API client, ads, IAP, notifications, cache, analytics

supabase/functions/
├── generate-image/      charge coins, call the AI model, store result, refund on failure
├── economy/             daily bonus, streaks, referrals, watermark unlock
├── confirm-purchase/    verify Google Play subscriptions
├── admob-ssv/           verify rewarded-ad callbacks and credit coins
├── upload-image/  mirror-image/  migrate-prompt-images/  split-prompts/
└── _shared/             shared logic + unit tests
```

## Getting started

```bash
git clone https://github.com/Zunairshaikh19/zunoai.git
cd zunoai
flutter pub get
flutter run
```

You will need your own Firebase project (`android/app/google-services.json`) and a Supabase project for the edge functions. See **[PRODUCTION_CHECKLIST.md](PRODUCTION_CHECKLIST.md)** for secrets, deploy order, AdMob, Play Console and App Check setup.

```bash
# Backend
supabase functions deploy economy generate-image confirm-purchase admob-ssv upload-image mirror-image split-prompts
firebase deploy --only firestore:rules

# Edge-function unit tests
deno test --allow-env --allow-net=none supabase/functions/_shared/lib_test.ts
```

## Related

- **[Zuno AI Admin](https://github.com/Zunairshaikh19/zunoai_admin)**: Flutter Web panel for styles, users, support, marketing and the coin economy.
