<p align="center">
  <img src="assets/branding/finmori-logo.png" alt="Finmori Logo" width="80" height="80" />
</p>

<h1 align="center">Finmori</h1>

<p align="center">
  <strong>Open-source fintech UI design system for mobile & web</strong><br/>
  Production-ready components, screen templates, and design tokens — built for React Native, Android, and the web.
</p>

<p align="center">
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><img src="https://img.shields.io/badge/React_Native_Web-0e101b?style=for-the-badge&logo=react&logoColor=61dafb" alt="React Native Web" /></a>
  <a href="https://github.com/KhoaSuperman/Finmori-Android"><img src="https://img.shields.io/badge/Android_(Compose)-0e101b?style=for-the-badge&logo=android&logoColor=3ddc84" alt="Android" /></a>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/license-MIT-10b981?style=flat-square" alt="MIT License" /></a>
  <a href="#"><img src="https://img.shields.io/badge/PRs-welcome-2f61f3?style=flat-square" alt="PRs Welcome" /></a>
  <a href="#"><img src="https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Web-8b5cf6?style=flat-square" alt="Platforms" /></a>
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb/stargazers"><img src="https://img.shields.io/github/stars/KhoaSuperman/Finmori-ReactNativeWeb?style=flat-square&color=f59e0b" alt="Stars" /></a>
</p>

<br/>

<p align="center">
  <img src="assets/branding/finmori-cover.jpg" alt="Finmori Design System Cover" width="100%" />
</p>

<br/>

## What is Finmori?

Finmori is an **open-source collection of UI design system repositories** targeting fintech and finance applications. Each repository is a **standalone, production-ready** implementation of the same design language — so you can pick the platform that fits your stack and start building immediately.

The design is based on the beautiful **Finmori Figma file by [Zoey Do](https://www.figma.com/community)** — a modern, clean fintech UI kit that we've brought to life across multiple platforms.

<br/>

## At a Glance

| | Stat |
|---|---|
| **Screens** | 8+ full app screens (Home, Analytics, Transactions, Goals, Profile, and more) |
| **Components** | 40+ production-ready UI components |
| **Design Tokens** | 100+ color, typography, spacing, and shadow tokens |
| **Platforms** | React Native (iOS + Android + Web), Native Android (Jetpack Compose) |
| **License** | MIT — free forever, no strings attached |

<br/>

## Repositories

### [Finmori React Native Web](https://github.com/KhoaSuperman/Finmori-ReactNativeWeb)

The **cross-platform** implementation using React Native for Web. One codebase that runs on iOS, Android, and the web as a responsive landing page + interactive component showcase.

| Tech | Version |
|------|---------|
| React Native | 0.83 |
| Expo SDK | ~55 |
| NativeWind | v4 |
| TailwindCSS | 3.4 |
| TypeScript | ~5.9 |
| Storybook | 10 |

**Highlights:**
- Full landing page with live component previews
- Storybook for isolated component development
- NativeWind v4 for Tailwind-powered styling
- Expo Router for file-based navigation
- Deployed on Vercel for instant web access

```bash
# Get started in seconds
git clone https://github.com/KhoaSuperman/Finmori-ReactNativeWeb.git
cd Finmori-ReactNativeWeb
npm install
npm run web        # Launch web at localhost:8081
npm run storybook  # Launch Storybook at localhost:6006
```

---

### [Finmori Android](https://github.com/KhoaSuperman/Finmori-Android)

The **native Android** implementation using Jetpack Compose and Material Design 3. A standalone design-system showcase app with token browsers and finance-oriented UI components.

| Tech | Details |
|------|---------|
| Jetpack Compose | Latest stable |
| Material Design 3 | Full MD3 theming |
| Kotlin | JDK 17 toolchain |
| Min SDK | 28 (Android 9+) |
| Target SDK | 36 |

**Highlights:**
- 267 color tokens imported from Figma (Light + Dark themes)
- Figma-to-Kotlin automated token pipeline via scripts
- Full design token browsers (color, typography, radius, spacing, shadow)
- 18+ finance-specific component showcases
- Vector drawable icons for payment methods, navigation, and branding

```bash
# Build the Android app
git clone https://github.com/KhoaSuperman/Finmori-Android.git
cd Finmori-Android/android
./gradlew build
```

<br/>

## App Screens

Real, full-screen app views ready to use in your projects. Every screen is responsive, production-tested, and follows the Finmori design language.

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/Homescreen.png" alt="Home Screen" width="200" /><br/>
      <strong>Home</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/AnalyticOverview.png" alt="Analytics Overview" width="200" /><br/>
      <strong>Analytics Overview</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/Analytic Breakdown screen.png" alt="Analytics Breakdown" width="200" /><br/>
      <strong>Analytics Breakdown</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/Transaction History.png" alt="Transaction History" width="200" /><br/>
      <strong>Transaction History</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/Add transaction.png" alt="Add Transaction" width="200" /><br/>
      <strong>Add Transaction</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/Goals screen.png" alt="Goals" width="200" /><br/>
      <strong>Goals</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/Goals Details.png" alt="Goal Details" width="200" /><br/>
      <strong>Goal Details</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/Profile and Settings.png" alt="Profile & Settings" width="200" /><br/>
      <strong>Profile & Settings</strong>
    </td>
  </tr>
</table>

<br/>

## Components

A rich library of reusable UI components organized by category. Each component is typed, accessible, and themeable.

### Foundation
Color tokens, typography scale, spacing system, shadows, and radius values — the building blocks of the entire design system.

### Basic Components
Buttons, Cards, Chips, Tags, Badges, Dividers, Section Titles, Media Slots — versatile primitives that compose into complex UIs.

### Forms & Inputs
Amount Input, Transaction Text Input, Search Field, Image Form — purpose-built form elements for fintech workflows.

### Navigation
Bottom Nav Bar, Tab Bar, Navigation Bar, Filter Chips, Home Indicator — everything you need for intuitive app navigation.

### Data Display
Balance Card, Activity Item, Billing Item, Income/Outcome Trend, Recap Card, Charts — rich data visualization components.

### Finance-Specific
Debit Card, Payment Method Icons, Card Type Icons, Category Breakdown, Expense Charts, Spending Analytics — components designed specifically for finance apps.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/Buttons.png" alt="Buttons" width="200" /><br/>
      <strong>Buttons</strong>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/BalanceCard.png" alt="Balance Card" width="200" /><br/>
      <strong>Balance Card</strong>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/BottomNavBar.png" alt="Bottom Navigation" width="200" /><br/>
      <strong>Bottom Navigation</strong>
    </td>
  </tr>
</table>

<br/>

## Why Finmori?

| Feature | Description |
|---|---|
| **Cross-Platform** | Available for React Native (iOS + Android + Web) and Native Android. Flutter support is planned. |
| **TypeScript First** | Full type safety, autocomplete, and compile-time checking for every component and token. |
| **Production Ready** | Accessibility baked in, dark mode support, responsive design, and real-world tested patterns. |
| **NativeWind v4** | Style with Tailwind CSS utilities in React Native. Familiar syntax with a powerful theming system. |
| **Figma-Aligned** | Components match the original Figma source pixel-for-pixel, with automated token import pipelines. |
| **MIT Licensed** | Completely free and open source. Use it commercially, modify it, distribute it — no restrictions. |

<br/>

## Design Credit

This project is based on the **Finmori** Figma design by **Zoey Do**, available on the Figma Community.

> *A huge thank you to Zoey Do for her incredible design work and dedication. Her attention to detail and creative vision made this UI kit possible. We're deeply grateful for her hard work and generosity in sharing this with the community.*

<br/>

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-0.83-61dafb?style=for-the-badge&logo=react&logoColor=white" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo_SDK-55-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/NativeWind-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="NativeWind" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-Latest-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Material_Design_3-MD3-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white" alt="Material Design 3" />
  <img src="https://img.shields.io/badge/Storybook-10-FF4785?style=for-the-badge&logo=storybook&logoColor=white" alt="Storybook" />
  <img src="https://img.shields.io/badge/Kotlin-JDK_17-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
</p>

<br/>

## Roadmap

- [x] React Native Web implementation (Expo + NativeWind)
- [x] Native Android implementation (Jetpack Compose + MD3)
- [x] Storybook component documentation
- [x] Figma-to-code token automation (Android)
- [x] Landing page with live component previews
- [ ] iOS-specific SwiftUI implementation
- [ ] Flutter implementation
- [ ] Full dark mode across all platforms
- [ ] Comprehensive documentation site
- [ ] Component playground / interactive explorer

<br/>

## Getting Started

Pick the platform that fits your needs:

| Platform | Repository | Command |
|----------|-----------|---------|
| **React Native + Web** | [Finmori-ReactNativeWeb](https://github.com/KhoaSuperman/Finmori-ReactNativeWeb) | `npm install && npm run web` |
| **Android** | [Finmori-Android](https://github.com/KhoaSuperman/Finmori-Android) | `cd android && ./gradlew build` |

<br/>

## Contributing

Contributions are welcome and appreciated! Whether it's fixing a bug, adding a component, improving documentation, or suggesting a feature — every bit helps.

1. **Fork** the repository you want to contribute to
2. **Create** a feature branch (`git checkout -b feature/amazing-component`)
3. **Commit** your changes (`git commit -m 'Add amazing component'`)
4. **Push** to the branch (`git push origin feature/amazing-component`)
5. **Open** a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

<br/>

## Star History

If Finmori helps you, please consider giving the repositories a star. It helps others discover the project and motivates continued development.

<p align="center">
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><strong>Star Finmori React Native Web</strong></a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;<a href="https://github.com/KhoaSuperman/Finmori-Android"><strong>Star Finmori Android</strong></a>
</p>

<br/>

## License

This project is licensed under the **MIT License** — free forever, no strings attached.

See [LICENSE](LICENSE) for the full text.

<br/>

---

<p align="center">
  <img src="assets/branding/logo-glow.png" alt="Finmori" width="32" height="32" /><br/>
  <strong>Finmori</strong><br/>
  <sub>Open source design system for modern finance apps</sub><br/><br/>
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb">React Native Web</a> · <a href="https://github.com/KhoaSuperman/Finmori-Android">Android</a> · <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb/issues">Report Bug</a> · <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb/issues">Request Feature</a>
</p>
