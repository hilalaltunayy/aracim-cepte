<div align="center">

<img src="assets/readme/hero-en.svg" width="100%" alt="Aracım Cepte — manage your car in one place: fuel, maintenance, expenses, reminders and documents">

<a href="README.md"><img src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-ge%C3%A7-35D0C5?style=for-the-badge&labelColor=0B2236" alt="Türkçe'ye geç"></a>&nbsp;<a href="README.en.md"><img src="https://img.shields.io/badge/English-active-72CBEA?style=for-the-badge&labelColor=0B2236" alt="English (active)"></a>&nbsp;<a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte"><img src="https://img.shields.io/badge/Google_Play-Get_it-2FAFEA?style=for-the-badge&logo=googleplay&logoColor=white&labelColor=0B2236" alt="Get it on Google Play"></a>

![Expo](https://img.shields.io/badge/Expo-SDK_57-72CBEA?style=flat-square&logo=expo&logoColor=72CBEA&labelColor=10283B) ![React Native](https://img.shields.io/badge/React_Native-0.86-35D0C5?style=flat-square&logo=react&logoColor=35D0C5&labelColor=10283B) ![React](https://img.shields.io/badge/React-19-72CBEA?style=flat-square&logo=react&logoColor=72CBEA&labelColor=10283B) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-2FAFEA?style=flat-square&logo=typescript&logoColor=2FAFEA&labelColor=10283B) ![Supabase](https://img.shields.io/badge/Supabase-Auth_%C2%B7_Postgres_%C2%B7_RLS-9EE6C9?style=flat-square&logo=supabase&logoColor=9EE6C9&labelColor=10283B) ![Zustand](https://img.shields.io/badge/Zustand-state-F6D58E?style=flat-square&labelColor=10283B) ![Vitest](https://img.shields.io/badge/Vitest-tests-C9B5F7?style=flat-square&logo=vitest&logoColor=C9B5F7&labelColor=10283B) ![Android](https://img.shields.io/badge/Android-first-35D0C5?style=flat-square&logo=android&logoColor=35D0C5&labelColor=10283B)

</div>

<br>

## 🚗 What is Aracım Cepte?

Aracım Cepte is an Expo-based mobile MVP that lets car owners in Turkey manage fuel, maintenance,
other expenses, reminders, body condition, inspection reports, notes and documents in a single
vehicle-focused interface. The data model and repository layer are designed to support multiple
vehicles.

> [!NOTE]
> **Live on Google Play.** From the store listing: Aracım Cepte is a vehicle management app that helps you keep track of the important information about your car in an organized and secure way. It is currently free and has no ads. The app itself is in Turkish.

<div align="center">

| 📱 Product | 💻 Build | 🧭 Architecture |
| :---: | :---: | :---: |
| [Screens](#-screens) · [Features](#-features) | [Setup](#-setup) · [Supabase](#-supabase-setup) | [Architecture overview](#-architecture-overview) |
| [Security and privacy](#-security-and-privacy) | [Commands](#-development-commands) · [Expo Go](#-expo-go-preview) · [Web](#-web-preview) | [QA and release](#-prompt-3-qa-and-release-checks) · [Troubleshooting](#-troubleshooting) |

</div>

## 📱 Screens

<table>
  <tr>
    <td width="25%"><img src="assets/readme/screenshots/01-tek-yerde-yonet.webp" alt="Manage your car in one place"></td>
    <td width="25%"><img src="assets/readme/screenshots/02-gecmis-ve-giderler.webp" alt="Track history and expenses"></td>
    <td width="25%"><img src="assets/readme/screenshots/03-araci-tanimla.webp" alt="Set up your car easily"></td>
    <td width="25%"><img src="assets/readme/screenshots/04-arac-dosyasi.webp" alt="Your vehicle file, always ready"></td>
  </tr>
  <tr>
    <td width="25%"><img src="assets/readme/screenshots/05-govde-durumu.webp" alt="Record body condition visually"></td>
    <td width="25%"><img src="assets/readme/screenshots/06-hatirlaticilar.webp" alt="Never miss a date with reminders"></td>
    <td width="25%"><img src="assets/readme/screenshots/07-ekspertiz-ve-belgeler.webp" alt="Inspection reports and documents at hand"></td>
    <td width="25%"><img src="assets/readme/screenshots/08-veriler-ve-ayarlar.webp" alt="You control your data and settings"></td>
  </tr>
</table>

<sub>The screens are the promotional images from the app's <a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte">Google Play listing</a> (in Turkish). The phone at the top is an animated illustration; its plate, mileage and amounts are examples.</sub>

## ✨ Features

<img src="assets/readme/features-en.svg" width="100%" alt="Features: fuel, service and expense logging, monthly report and cost per km, reminders, documents, body condition and inspection, vehicle history and notes">

## 🧰 Tech stack

- Expo SDK 57, React Native 0.86, React 19 and strict TypeScript
- Expo Router
- Supabase Auth, Postgres, RLS and a private Storage bucket
- Zustand and AsyncStorage
- React Native StyleSheet, SVG and Linear Gradient
- Expo Notifications, Image Picker and Document Picker
- Vitest and Expo ESLint

## 📋 Prerequisites

- Node.js 20 or later (this project was verified with Node.js 24)
- npm
- An up-to-date Expo Go for physical preview
- Docker Desktop running, for local Supabase
- A Supabase project, for remote use

## 📦 Setup

```powershell
npm install
Copy-Item .env.example .env
```

In `.env`, enter only the project values that may be used in the mobile client:

```dotenv
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_LEGACY_ANON_KEY
```

> [!CAUTION]
> Do not add the `service_role` key, a secret key or the database password to the mobile app.

## 🟢 Supabase setup

**Local development**

```powershell
npx supabase start
npx supabase db reset
npx supabase gen types typescript --local > src/data/supabase/database.types.ts
```

**Remote project**

```powershell
npx supabase login
npx supabase link --project-ref YOUR_PROJECT_REF
npx supabase db push
```

After the browser login completes, take the `.env` values from the **Connect** screen in the
Dashboard. The mobile app may use a publishable key or the legacy anon key; a secret/service-role
key may not be used.

## 💻 Development commands

```powershell
npm run start:clear
npm run android
npm run web
npm run typecheck
npm run lint
npm test
npx expo-doctor
```

## 📲 Expo Go preview

1. Make sure the computer and the phone are on the same Wi-Fi network.
2. Run `npm run start:clear` in the project root.
3. Install Expo Go on the Android phone and scan the QR code shown in the terminal with Expo Go.
4. If LAN access is blocked, use `npx expo start --tunnel`.

Local notifications work in Expo Go. Remote push notifications are out of scope for this MVP.

## 🌐 Web preview

```powershell
npm run web
```

> [!TIP]
> The web preview is for quick visual checks. System notifications, file-opening behaviour,
> photo permissions and native device integrations may differ by browser; the final review should
> be done on a physical Android device.

## 🧪 Prompt 3 QA and release checks

<details>
<summary><b>Show commands and related documents</b></summary>

<br>

```powershell
npm run test:coverage
npm run qa:remote:probe
npx supabase db query --linked --file supabase/tests/rls_negative.sql
npx expo export --platform web --output-dir .qa-export/web --clear
npx expo export --platform android --output-dir .qa-export/android --clear
```

Use the [QA seed document](docs/qa-seed.md) for deterministic fixtures and authenticated remote
CRUD commands, the [Supabase Auth redirect document](docs/supabase-auth-redirects.md) for password
return URLs, the [calculation specification](docs/calculation-specification.md) for numeric rules,
the [acceptance list](docs/manual-acceptance-test.md) for manual testing and the
[release-readiness report](docs/release-readiness.md) for remaining risks.

</details>

## 🧭 Architecture overview

<img src="assets/readme/architecture-en.svg" width="100%" alt="Architecture: src/app screens → src/store Zustand → src/domain AppRepository → src/data SupabaseAppRepository → Supabase Auth, Postgres + RLS, private Storage">

Route files under `src/app` only compose screens. Domain models live in `src/domain`, Supabase
and mappers in `src/data`, feature logic in `src/features`, shared UI and pure calculations in
`src/shared`, and non-session client state in `src/store`. See the
[architecture document](docs/architecture.md) and the [database document](docs/database.md) for
details. The linked documents are in Turkish.

## 🔐 Security and privacy

| Layer | How it is protected |
| --- | --- |
| Data access | User-scoped **RLS**; queries are owner / vehicle scoped |
| Documents | **Private Storage bucket** and short-lived **signed URLs** |
| Keys | Only a publishable / anon key in the mobile client; never `service_role` |
| Local storage | AsyncStorage only for the session and non-sensitive preferences |
| Store declaration | No data shared with third parties · encrypted in transit · data deletion can be requested |

Legal texts (Turkish): [Privacy policy](docs/legal/gizlilik-politikasi.md) · [KVKK notice](docs/legal/kvkk-aydinlatma-metni.md) · [KVKK requests and account deletion](docs/legal/kvkk-basvuru-ve-hesap-silme.md) · [Retention and deletion policy](docs/legal/saklama-ve-silme-politikasi.md)

## 🧯 Troubleshooting

<details>
<summary><b>Common situations</b></summary>

<br>

- “Supabase bağlantısı henüz yapılandırılmadı” (Supabase connection not configured yet): create
  the `.env` file and restart the Expo server.
- Docker pipe/engine error: open Docker Desktop and wait until the Server version appears in
  `docker version`.
- Network error: put the phone and computer on the same network or use the Expo tunnel.
- Notification denied: enable the permission in the device's app settings.
- Metro cache: `npm run start:clear`.

</details>

<sub>The Android package name and iOS bundle identifier are set to `com.hilalaltunay.aracimcepte`.
The global uniqueness of this identifier should be verified before store registration.</sub>

<br>

<img src="assets/readme/footer.svg" width="100%" alt="">

<div align="center"><sub><a href="#">↑ Back to top</a> · <a href="README.md">Türkçe</a> · <a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte">Google Play</a></sub></div>
