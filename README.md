# Eventify

> A full-stack event discovery platform built for Malaysia — browse, register, and manage events across web and mobile.

[![API](https://img.shields.io/badge/API-Laravel%2013-FF2D20?logo=laravel&logoColor=white)](https://github.com/ivanfwc/my_event_api)
[![Web](https://img.shields.io/badge/Web-Vue%203%20%2B%20Inertia-41B883?logo=vuedotjs&logoColor=white)](https://github.com/ivanfwc/my_event_web)
[![Mobile](https://img.shields.io/badge/Mobile-Flutter%203-02569B?logo=flutter&logoColor=white)](https://github.com/ivanfwc/my_event_app)

---

## What is Eventify?

Eventify lets anyone discover upcoming events in Malaysia without signing up. Registered customers can secure their spot, track tickets, and manage registrations — on the web or from their phone. Organizers create and manage events through a dedicated portal, while super admins oversee the entire platform.

---

## Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [my_event_api](https://github.com/ivanfwc/my_event_api) | REST API — auth, events, registrations | Laravel 13, Sanctum, PostgreSQL |
| [my_event_web](https://github.com/ivanfwc/my_event_web) | Web portal — public landing, customer, organizer, admin | Laravel 13, Inertia.js, Vue 3, Tailwind CSS |
| [my_event_app](https://github.com/ivanfwc/my_event_app) | Customer mobile app | Flutter 3, Riverpod, go_router, Dio |

---

## Architecture

```
                        ┌───────────────────────────┐
                        │       my_event_api         │
                        │                           │
  ┌─────────────────┐   │  Laravel 13 + Sanctum     │
  │  my_event_web   │──▶│  REST API (Bearer token)  │
  │  Inertia / Vue  │   │                           │
  └─────────────────┘   │  PostgreSQL               │
                        │  File Storage (public)    │
  ┌─────────────────┐   │  Scheduled event expiry   │
  │  my_event_app   │──▶│                           │
  │  Flutter / iOS  │   └───────────────────────────┘
  └─────────────────┘
```

- The **web app** talks to the API via HTTP — Inertia handles web-session flows; admin/organizer pages call the API directly.
- The **mobile app** exclusively uses the REST API with Bearer token auth (Sanctum).
- Both share the same backend — events created on the web appear immediately in the mobile app.

---

## Features

### For everyone (no login required)
- Browse all upcoming events
- Search by keyword, filter by Free / Paid
- See events happening right now (live badge)
- Full event detail — description, date, location on map, price, spots left

### For customers
- Register with first name, last name, username, email and password
- Register for events — receive a unique reference code (e.g. `EVT-A1B2C3D4`)
- Cancel registrations
- My Tickets — upcoming and past
- Session persists across app restarts

### For organizers (web)
- Create and manage events with images, Google Maps location, capacity, pricing
- Set event status — active / expired / cancelled
- View registration counts per event

### For super admins (web)
- Full user management — create, edit, deactivate, delete
- Create and manage organizer accounts
- Full event management across all organizers

---

## Tech Stack

### API (`my_event_api`)

| | |
|-|-|
| Framework | Laravel 13 |
| Auth | Laravel Sanctum (Bearer tokens) |
| Database | PostgreSQL |
| File storage | Laravel public disk |
| Background jobs | Laravel Console Commands (event expiry) |

### Web (`my_event_web`)

| | |
|-|-|
| Framework | Laravel 13 + Inertia.js |
| Frontend | Vue 3 (Composition API) |
| Styling | Tailwind CSS |
| Maps | Google Maps JavaScript API + Places Autocomplete |
| Auth | Laravel Breeze (session-based) |

### Mobile (`my_event_app`)

| | |
|-|-|
| Framework | Flutter 3 (Dart SDK ^3.12) |
| State management | Riverpod 2 (StateNotifierProvider) |
| Navigation | go_router 15 |
| HTTP | Dio 5 (Bearer token interceptor) |
| Storage | shared_preferences |
| Fonts | Google Fonts — Sora |
| Images | cached_network_image |

---

## Local Setup

### Prerequisites
- PHP 8.2+, Composer, Laravel Sail (Docker)
- PostgreSQL
- Node.js 18+, npm
- Flutter 3.x SDK

### 1. API

```bash
git clone https://github.com/ivanfwc/my_event_api
cd my_event_api
cp .env.example .env          # configure DB credentials + GOOGLE_MAPS_API_KEY
composer install
sail up -d
sail artisan key:generate
sail artisan migrate
sail artisan storage:link
```

### 2. Web

```bash
git clone https://github.com/ivanfwc/my_event_web
cd my_event_web
cp .env.example .env
composer install
npm install && npm run dev
sail artisan migrate          # shares DB with API
```

### 3. Mobile app

```bash
git clone https://github.com/ivanfwc/my_event_app
cd my_event_app
flutter pub get

# iOS Simulator (API running on localhost)
flutter run

# Production build
flutter run --dart-define=BASE_URL=https://your-api.com/api
```

> The mobile app defaults to `http://localhost/api` — suitable for iOS Simulator with a local API server running via Sail.

---

## Roadmap

| Phase | Status | Description |
|-------|--------|-------------|
| 1 — Foundation | ✅ Complete | API, web portal, Flutter app, Maps, auth, registrations |
| 2 — Infrastructure | 🔄 In progress | CI/CD (GitHub Actions), VPS deployment, SSL |
| 3 — Polish | 📋 Planned | Push notifications, event sharing, email confirmations |
| 4 — Growth | 🔮 Future | Paid events, categories, multi-language, organizer self-registration |

---

## Who is it for?

**Malaysia-based event-goers** who want a friction-free way to discover and attend events — from university fairs to corporate conferences to community meetups — without a sign-up wall getting in the way.

---

## License

MIT
