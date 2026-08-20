# AstroVerse Android

Android-first Jetpack Compose client for a full-stack astrology consultation marketplace. The structure follows the supplied product specification and keeps external services behind API boundaries.

## Included in this starter
- Mobile-first Material 3 UI and bottom navigation
- Home dashboard, astrologer discovery, profiles, chat, bookings, wallet, horoscope, kundli and profile
- API-ready network dependency stack (Ktor + Kotlin Serialization)
- Permissions prepared for notifications, microphone and camera
- Original branding: AstroVerse

## Required backend integrations
The production specification calls for REST/WebSocket APIs, PostgreSQL, Redis, JWT/OTP auth, Razorpay, FCM, storage, WebRTC/signaling, and an AstrologyProvider abstraction. Those services are intentionally not faked as live integrations in this standalone Android starter.

Suggested API base URL:
`https://api.example.com/api`

Suggested production modules:
`auth`, `users`, `astrologers`, `categories`, `consultations`, `bookings`, `chat`, `calls`, `wallet`, `payments`, `withdrawals`, `reviews`, `horoscope`, `kundli`, `compatibility`, `notifications`, `coupons`, `support`, `admin`.

## Build
Open this folder in Android Studio (Ladybug or newer), let Gradle sync, then Run.

No real secrets are included.
