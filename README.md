<div align="center">

<img src="assets/images/icon.png" width="128" alt="bizzbridge logo: a mirrored red B beside a white B">

# bizzbridge mobile

**Find skilled craftspeople in Lagos, send a request and follow the job from start to finish.**

The Android and iOS app for [bizzbridge](https://github.com/otikanelson/BizzBridge), an open-source artisan marketplace.

![Expo SDK 58](https://img.shields.io/badge/Expo-SDK_58-ef4444?logo=expo&logoColor=white&labelColor=111827)
![React Native 0.88](https://img.shields.io/badge/React_Native-0.88-ef4444?logo=react&logoColor=white&labelColor=111827)
![TypeScript](https://img.shields.io/badge/TypeScript-6-ef4444?logo=typescript&logoColor=white&labelColor=111827)
![Android and iOS](https://img.shields.io/badge/Platform-Android_+_iOS-fbbf24?labelColor=111827)

[Features](#features) ·
[Run it](#run-it) ·
[Project structure](#project-structure) ·
[Build and publish](#build-and-publish) ·
[**Website**](https://bizzbridge.vercel.app)

<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/bizzbridge-app-ad.jpeg" width="18.6%" alt="Welcome screen with buttons to browse services or join as an artisan">
<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/bizzbridge-app-home.jpeg" width="17.5%" alt="Home screen with search, featured services and categories">
<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/bizzbridge-app-services.jpeg" width="19.3%" alt="List of services with ratings, prices and locations">
<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/bizzbridge-app-service.jpeg" width="19.1%" alt="A metalwork service with three priced options and a request button">
<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/bizzbridge-app-dash.jpeg" width="19.5%" alt="Artisan dashboard with job counts and a new request to accept or decline">

<sub>Welcome · Home · Services · Service details · Artisan dashboard</sub>

</div>

## Features

<img src="https://raw.githubusercontent.com/otikanelson/BizzBridge/main/WhatsApp%20Image%202026-12-24%20at%2005.53.23.jpeg" align="right" width="38%" alt="Four screens: services list, service details, chat with a customer, and the advert builder preview">

**For customers**

- Search by craft, Lagos LGA and price, and save services for later
- Request a service at a fixed, tiered or quoted price
- Track each order from request to review
- Try everything with one tap on a shared demo account

**For artisans**

- Accept or decline requests from a dashboard that also shows jobs, listings and ratings
- Add and edit services with photos from the camera or gallery
- Build an advert for each service and preview it before it goes live

**For everyone**

- Chat about a request without leaving the app
- Push notifications for requests, bookings and messages
- Light and dark themes
- Screens you have already opened still show without a connection
- Block, report, change your password or delete your account

> [!NOTE]
> This is a demo with sample data. bizzbridge does not handle payments, and generated agreements are samples, not legal
> documents.

<br clear="right">

## Run it

You need **Node 22** and [Expo Go](https://expo.dev/go) on your phone, or an Android emulator.

**1. Install**

```bash
git clone https://github.com/otikanelson/Bizzbridge-mobile-app.git
cd Bizzbridge-mobile-app
npm install
cp .env.example .env
```

**2. Choose an API**

| API | What to do |
| --- | --- |
| **The live demo API** (quickest) | In `.env`, set `EXPO_PUBLIC_API_URL=https://biz-bridge-marketplacebackend.vercel.app/api` |
| **Your own computer** | Leave `EXPO_PUBLIC_API_URL` empty and [start the backend](https://github.com/otikanelson/BizzBridge#getting-started). The app finds it on port 5000 |

**3. Start**

```bash
npx expo start
```

Scan the QR code with Expo Go, or press `a` for an Android emulator. Your phone and computer must be on the same Wi-Fi.
After changing `.env`, restart with `npx expo start -c`.

> [!TIP]
> If the app opens but nothing loads from your own computer, Windows Firewall is usually blocking port 5000. Allow
> Node.js on private networks.

| Command | What it does |
| --- | --- |
| `npm run typecheck` | Check types with TypeScript |
| `npm run lint` | Run ESLint |
| `npm test` | Run the unit tests |

## Project structure

```
src/app/          one file per screen; the path is the address, same as the website
src/components/   ui (buttons, inputs, sheets), layout, home, services, orders
src/api/          calls to the backend
src/hooks/        queries.ts holds every server read
src/lib/          formatting, order logic, validation, push, navigation
src/context/      login state, toasts
src/theme/        colours (light and dark) and fonts
```

Built with Expo Router, TanStack Query, Zod and Reanimated. The login token is kept in the phone's Keychain or Keystore.

<details>
<summary><b>How screens map to the website</b></summary>

<br>

| Website | App |
| --- | --- |
| `/`, `/services`, `/services/:id`, `/profile/:id`, `/about` | same |
| `/dashboard` | same: orders for customers, seller dashboard for artisans |
| `/ServicesAdd`, `/ServicesAdd/:id`, `/ServicesManagement`, `/profile/edit` | same |
| advert step in ServicesAdd | `/advert/:serviceId` |
| request dialog | `/services/:id/request` |
| order cards | also `/orders/request/:id` and `/orders/booking/:id` |
| not on the website | `/messages`, `/notifications`, `/saved`, `/addresses`, `/settings`, `/report`, `/forgot-password`, `/welcome` |

</details>

## Build and publish

```bash
npx eas-cli@latest login
npx eas-cli@latest init                                     # creates the project and its id
npx eas-cli@latest build -p android --profile preview       # an APK to install directly
npx eas-cli@latest build -p android --profile production    # an AAB for Google Play
```

`extra.eas.projectId` in `app.json` must hold your project id. If `eas init` doesn't fill it in, paste it there.

<details>
<summary><b>Backend settings the app relies on</b></summary>

<br>

- `CLOUDINARY_URL` for photo uploads. Vercel's disk is read-only, so photos can't be saved without it.
- `MAIL_PROVIDER=resend`, `RESEND_API_KEY` and `MAIL_FROM` for real email. "Forgot password" stays hidden while the
  provider is `demo`.

</details>

<details>
<summary><b>Push notifications</b></summary>

<br>

Push needs the EAS project id and a real build. It doesn't work in Expo Go on Android. Android also needs
[Firebase credentials](https://docs.expo.dev/push-notifications/fcm-credentials/).

</details>

<details>
<summary><b>Before the app stores</b></summary>

<br>

- Publish a privacy policy page and add its address to both store listings.
- Decide who reads the `reports` collection in MongoDB. There is no admin screen for it.
- Change `com.bizzbridge.mobile` in `app.json` now if you want another id. It is fixed after the first release.
- For website links to open the app, host `/.well-known/assetlinks.json` (Android) and
  `/.well-known/apple-app-site-association` (iOS) on the website.

</details>

## Built by

| Name | Role | Links |
| --- | --- | --- |
| **Otika Somto Nelson** | Mobile Developer | [GitHub](https://github.com/otikanelson) · [LinkedIn](https://www.linkedin.com/in/otika-somtochukwu-0318622b2/) · [Portfolio](https://nelsonotika.vercel.app/) |
| **Opara Chukwemeka Victor** | Backend Specialist | [GitHub](https://github.com/whitebl3ck) · [LinkedIn](https://www.linkedin.com/in/vopara/) |

## License

MIT, the same as the [main bizzbridge repo](https://github.com/otikanelson/BizzBridge/blob/main/LICENSE).
