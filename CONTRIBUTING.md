# Contributing to Finmori

Thank you for your interest in contributing to Finmori! This guide will help you get started.

## How to Contribute

### Reporting Bugs

- Use the **Issues** tab in the relevant repository
- Include steps to reproduce, expected behavior, and actual behavior
- Add screenshots or screen recordings when possible
- Mention your platform, OS version, and relevant dependency versions

### Suggesting Features

- Open an issue with the `enhancement` label
- Describe the use case and why it would be valuable
- If possible, include mockups or references

### Submitting Code

1. **Fork** the repository
2. **Clone** your fork locally
3. **Create** a feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make** your changes following the conventions below
5. **Test** your changes thoroughly
6. **Commit** with a clear message:
   ```bash
   git commit -m "Add: brief description of your change"
   ```
7. **Push** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
8. **Open** a Pull Request against `main`

## Code Conventions

### React Native Web (Finmori-ReactNativeWeb)

- Use `<Typography>` instead of raw `<Text>` for all text elements
- Style with NativeWind / TailwindCSS classes via `className`
- Use the `cn()` utility for conditional class merging
- Follow the existing component structure in `src/components/ui-kit/`
- Add Storybook stories (`.stories.tsx`) for new components
- Use TypeScript strict mode — no `any` types unless absolutely necessary

### Android (Finmori-Android)

- Use Jetpack Compose for all UI
- Follow Material Design 3 guidelines
- Use the existing theme tokens from `ui/theme/`
- Add showcase screens for new components
- Follow Kotlin coding conventions

### General

- Write meaningful commit messages (prefix with Add, Fix, Update, Remove, Refactor)
- Keep PRs focused — one feature or fix per PR
- Update documentation if your change affects the public API
- Ensure no linting errors before submitting

## Project Structure

```
Finmori/
├── README.md            # This landing page
├── CONTRIBUTING.md      # You're reading it
├── LICENSE              # MIT License
└── assets/
    ├── branding/        # Logo and cover images
    └── screenshots/     # App screen previews
```

Each platform has its own repository:

- **[Finmori-ReactNativeWeb](https://github.com/KhoaSuperman/Finmori-ReactNativeWeb)** — React Native + Expo + NativeWind
- **[Finmori-Android](https://github.com/KhoaSuperman/Finmori-Android)** — Jetpack Compose + Material Design 3

## Need Help?

- Open an issue in the relevant repository
- Tag it with `question` if you need guidance

Thank you for helping make Finmori better!
