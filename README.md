<p align="center">
  <img src="assets/branding/finmori-logo.png" alt="Finmori Logo" width="80" height="80" />
</p>

<h1 align="center">Finmori</h1>

<p align="center">
  <strong>Figma file → Production apps. Open source, multi-platform, zero handoff.</strong><br/>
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

<p align="center">
  <img src="https://img.shields.io/badge/Figma-Source-ff7262?style=flat-square&logo=figma&logoColor=white" />
  <img src="https://img.shields.io/badge/Vibe_Coded-✨-a855f7?style=flat-square" />
  <img src="https://img.shields.io/badge/2_Platforms-1_Design-10b981?style=flat-square" />
</p>

<br/>

<p align="center">
  <img src="assets/branding/finmori-cover.jpg" alt="Finmori Design System Cover" width="100%" />
</p>

<br/>

## What is Finmori?

Finmori is an **open-source collection of UI design system repositories** targeting fintech and finance applications. Each repository is a **standalone, production-ready** implementation of the same design language — so you can pick the platform that fits your stack and start building immediately.

The design is based on the beautiful **Finmori Figma file by [Zoey Do](https://www.figma.com/community/file/1621166836274739738/free-finmori-smart-budget-expense-tracker-ui-kit)** — a modern, clean fintech UI kit that we've brought to life across multiple platforms.

> Built by converting the Figma design system directly to code — no mockups, no handoff, just ship.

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

### <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><img src="https://img.shields.io/badge/Finmori_React_Native_Web-0e101b?style=for-the-badge&logo=react&logoColor=61dafb" alt="Finmori React Native Web" /></a>

The **cross-platform** implementation using React Native for Web. One codebase that runs on iOS, Android, and the web as a responsive landing page + interactive component showcase.

<p>
  <img src="https://img.shields.io/badge/React_Native-0.83-61dafb?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Expo_SDK-55-000020?style=flat-square&logo=expo&logoColor=white" />
  <img src="https://img.shields.io/badge/NativeWind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-3.4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Storybook-10-FF4785?style=flat-square&logo=storybook&logoColor=white" />
</p>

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

### <a href="https://github.com/KhoaSuperman/Finmori-Android"><img src="https://img.shields.io/badge/Finmori_Android-0e101b?style=for-the-badge&logo=android&logoColor=3DDC84" alt="Finmori Android" /></a>

The **native Android** implementation using Jetpack Compose and Material Design 3. A standalone design-system showcase app with token browsers and finance-oriented UI components.

<p>
  <img src="https://img.shields.io/badge/Jetpack_Compose-Latest-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img src="https://img.shields.io/badge/Material_3-MD3-6750A4?style=flat-square&logo=materialdesign&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-JDK_17-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Min_SDK-28_(Android_9+)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Target_SDK-36-3DDC84?style=flat-square&logo=android&logoColor=white" />
</p>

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

## Video Demos

Watch each screen and component being built live. Every phase maps to a full app screen with its individual component walkthroughs.

### 🏠 Phase 1: Home Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=ZsAK5t13h_I)

| Component | Video |
|---|---|
| 💳 Card | [Watch](https://www.youtube.com/watch?v=ODhdqLoQas0) |
| 📱 BottomNavBar | [Watch](https://www.youtube.com/watch?v=wYwLXrjTZ6c) |
| 📄 BillingItem | [Watch](https://www.youtube.com/watch?v=hnTXU4ZC_j8) |
| 💰 BalanceCard | [Watch](https://www.youtube.com/watch?v=NpxXw1KXGRk) |
| 🔘 Buttons | [Watch](https://www.youtube.com/watch?v=hz-ogXuM6VY) |
| 🕒 ActivityItem | [Watch](https://www.youtube.com/watch?v=k3hljHOdl34) |
| 📈 Income Outcome Trend Card | [Watch](https://www.youtube.com/watch?v=AKbY-Alz3yk) |
| 🖼️ Image Form | [Watch](https://www.youtube.com/watch?v=YqOvMm8-Vyk) |
| 🏷️ Chip | [Watch](https://www.youtube.com/watch?v=hFP-KIkXxLI) |
| 🎨 Card Type Icon | [Watch](https://www.youtube.com/watch?v=ViPcHHMfFpg) |
| 💸 Payment Method Icon | [Watch](https://www.youtube.com/watch?v=DfGJ8n05zZc) |
| ➖ Text Divider | [Watch](https://www.youtube.com/watch?v=IZcsHelrCBQ) |
| 🎥 Media Slot | [Watch](https://www.youtube.com/watch?v=m9VyIA0BsQA) |
| 📝 Section Title | [Watch](https://www.youtube.com/watch?v=-BDH5l9q7Uw) |

### ➕ Phase 2: Add Transaction Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=Y_sMJK3bLSw)

| Component | Video |
|---|---|
| 🔝 NavigationBar | [Watch](https://www.youtube.com/watch?v=2tYLfm4YffY) |
| 📑 List Item | [Watch](https://www.youtube.com/watch?v=3U9m5LBBTVA) |
| 📏 HomeIndicatorBar | [Watch](https://www.youtube.com/watch?v=AOzcZVmmC9Y) |
| 📑 Tab Item | [Watch](https://www.youtube.com/watch?v=JWKGmupeWCY) |
| ⌨️ Transaction Text Input | [Watch](https://www.youtube.com/watch?v=KMzypizwElU) |
| 📋 Card Menu Item | [Watch](https://www.youtube.com/watch?v=XZ2io_TJorM) |
| 📊 Tab Bar | [Watch](https://www.youtube.com/watch?v=u8gVXVDGTFQ) |
| 💵 Amount Input | [Watch](https://www.youtube.com/watch?v=vwRA3Z8nfB4) |

### 📜 Phase 3: Transaction History Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=vH1pxP7g3P4)

| Component | Video |
|---|---|
| 🔍 Search Field | [Watch](https://www.youtube.com/watch?v=SwMdxdBG0zY) |
| 🔘 Filter Chip | [Watch](https://www.youtube.com/watch?v=O2hn5q25sVE) |

### 📊 Phase 4: Analytic Overview Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=IDe2oMmvP-o)

| Component | Video |
|---|---|
| 📂 Income Expense Card | [Watch](https://www.youtube.com/watch?v=O9v7GjhOXhs) |
| 📉 Income Expense Chart | [Watch](https://www.youtube.com/watch?v=myfZkGcZXHM) |
| 💬 Tooltip | [Watch](https://www.youtube.com/watch?v=ky1jI6qtvZQ) |
| 📊 Spending Chart | [Watch](https://www.youtube.com/watch?v=EOB1tIKgaPo) |

### 🔍 Phase 5: Analytic Breakdown Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=rq9EjjNM2O0)

| Component | Video |
|---|---|
| 📁 Category Icon | [Watch](https://www.youtube.com/watch?v=7OHS3WKOZ0E) |
| 🥧 Expense Chart | [Watch](https://www.youtube.com/watch?v=ZJt4ISGFiU0) |
| 📍 Category Breakdown Item | [Watch](https://www.youtube.com/watch?v=qXppKvbp6E0) |

### 🎯 Phase 6: Goals Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=OfAY4OouxU8)

| Component | Video |
|---|---|
| ⚙️ ProgressBar With Controller | [Watch](https://www.youtube.com/watch?v=K5hlYMKAEWw) |
| 🤏 GoalsCardMinimize | [Watch](https://www.youtube.com/watch?v=NPA2jRsFI5U) |
| 🃏 GoalsCardDefault | [Watch](https://www.youtube.com/watch?v=w8MeMSokiZc) |
| 📜 GoalsCardDetails | [Watch](https://www.youtube.com/watch?v=WnlIVBuQnBE) |
| 🏷️ Tag | [Watch](https://www.youtube.com/watch?v=K5hlYMKAEWw) |

### 🔎 Phase 7: Goals Details Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=x8uONYz6h80)

| Component | Video |
|---|---|
| 🆕 Recap Card New | [Watch](https://www.youtube.com/watch?v=OIx0DFXuDfQ) |

### 👤 Phase 8: Profile & Settings Screen

[▶ Watch Screen](https://www.youtube.com/watch?v=BI69C8BRwzA)

| Component | Video |
|---|---|
| 👤 Avatar With Icon | [Watch](https://www.youtube.com/watch?v=W4VcKYnd86k) |
| ⚙️ Setting Single | [Watch](https://www.youtube.com/watch?v=zUZ6cuyUPJU) |

### 🎮 Interactive Playground

Explore all components live at **[finmori-uikits.vercel.app](https://finmori-uikits.vercel.app/)**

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
    <td align="center" width="20%">
      <img src="assets/screenshots/Card.png" alt="Card" width="160" /><br/>
      <strong>Card</strong>
    </td>
    <td align="center" width="20%">
      <img src="assets/screenshots/Expense Chart.jpg" alt="Expense Chart" width="160" /><br/>
      <strong>Expense Chart</strong>
    </td>
    <td align="center" width="20%">
      <img src="assets/screenshots/IncomeExpenseChart.jpg" alt="Income vs Expense Chart" width="160" /><br/>
      <strong>Income vs Expense</strong>
    </td>
    <td align="center" width="20%">
      <img src="assets/screenshots/SpendingChart.jpg" alt="Spending Chart" width="160" /><br/>
      <strong>Spending Chart</strong>
    </td>
    <td align="center" width="20%">
      <img src="assets/screenshots/Version=Minimize.png" alt="Goals Card Minimized" width="160" /><br/>
      <strong>Goals Card</strong>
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
| **Built Different** | Figma file → working React Native + Android. No design drift. |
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

| Platform | Repository | Quick Start |
|----------|-----------|-------------|
| **React Native + Web** | <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><img src="https://img.shields.io/badge/Finmori--ReactNativeWeb-0e101b?style=flat-square&logo=react&logoColor=61dafb" /></a> | `npm install && npm run web` |
| **Android** | <a href="https://github.com/KhoaSuperman/Finmori-Android"><img src="https://img.shields.io/badge/Finmori--Android-0e101b?style=flat-square&logo=android&logoColor=3DDC84" /></a> | `cd android && ./gradlew build` |
| **iOS (SwiftUI)** | <img src="https://img.shields.io/badge/Coming_Soon-64748b?style=flat-square&logo=apple&logoColor=white" /> | — |
| **Flutter** | <img src="https://img.shields.io/badge/Coming_Soon-64748b?style=flat-square&logo=flutter&logoColor=white" /> | — |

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
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><img src="https://img.shields.io/badge/⭐_Star_React_Native_Web-2f61f3?style=for-the-badge&logo=github&logoColor=white" /></a>&nbsp;&nbsp;
  <a href="https://github.com/KhoaSuperman/Finmori-Android"><img src="https://img.shields.io/badge/⭐_Star_Android-3DDC84?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<br/>

## License

This project is licensed under the **MIT License** — free forever, no strings attached.

See [LICENSE](LICENSE) for the full text.

<br/>

---

<p align="center">
  <img src="assets/branding/finmori-logo.png" alt="Finmori" width="32" height="32" /><br/>
  <strong>Finmori</strong><br/>
  <sub>Open source design system for modern finance apps</sub><br/><br/>
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb"><img src="https://img.shields.io/badge/React_Native_Web-61dafb?style=flat-square&logo=react&logoColor=white" /></a>&nbsp;
  <a href="https://github.com/KhoaSuperman/Finmori-Android"><img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" /></a>&nbsp;
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb/issues"><img src="https://img.shields.io/badge/Report_Bug-FF6B6B?style=flat-square&logo=github&logoColor=white" /></a>&nbsp;
  <a href="https://github.com/KhoaSuperman/Finmori-ReactNativeWeb/issues"><img src="https://img.shields.io/badge/Request_Feature-8b5cf6?style=flat-square&logo=github&logoColor=white" /></a>
</p>
