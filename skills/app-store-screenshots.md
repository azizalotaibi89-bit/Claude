---
name: app-store-screenshots
source: https://github.com/ParthJadhav/app-store-screenshots
stars: 3642
description: Use when building App Store or Google Play screenshot pages, generating exportable marketing screenshots for iOS and/or Android apps, or creating programmatic screenshot generators with Next.js. Triggers on app store, play store, screenshots, marketing assets, html-to-image, phone mockup, android screenshots, feature graphic.
---

# App Store & Google Play Screenshots Generator

## Overview

Build a Next.js page that renders App Store **and** Google Play screenshots as **advertisements** (not UI showcases) and exports them via `html-to-image` at Apple's and Google's required resolutions. Screenshots are the single most important conversion asset on both stores.

Supported devices out of the box:
- **iPhone** (portrait) — Apple App Store
- **iPad** (portrait) — Apple App Store
- **Android Phone** (portrait) — Google Play
- **Android Tablet 7"** (portrait + landscape) — Google Play
- **Android Tablet 10"** (portrait + landscape) — Google Play
- **Feature Graphic** (landscape banner, 1024×500) — Google Play store listing header

## Core Principle

**Screenshots are advertisements, not documentation.** Every screenshot sells one idea. If you're showing UI, you're doing it wrong — you're selling a *feeling*, an *outcome*, or killing a *pain point*.

## Step 1: Ask the User These Questions

Before writing ANY code, ask the user all of these. Do not proceed until you have answers:

### Required

1. **App screenshots** — "Where are your app screenshots? (PNG files of actual device captures)"
2. **App icon** — "Where is your app icon PNG?"
3. **Brand colors** — "What are your brand colors? (accent color, text color, background preference)"
4. **Font** — "What font does your app use? (or what font do you want for the screenshots?)"
5. **Feature list** — "List your app's features in priority order. What's the #1 thing your app does?"
6. **Number of slides** — "How many screenshots do you want? (5-10 is standard)"
7. **Visual style** — "Pick one or describe your own: clean/minimal, bold/colorful, dark/premium, gradient-heavy, editorial"
8. **Target platforms** — "Which platforms? Apple App Store, Google Play, or both?"

### Optional (ask only if not clear from context)

9. **Locale(s)** — "Do you need multiple languages? If so, list them."
10. **Theme presets** — "Do you want one look, or multiple reusable presets (e.g. dark + light)?"
11. **RTL locales** — "Do any of your languages read right-to-left? (Arabic, Hebrew, etc.)"

## Step 2: Project Setup

Use the user's existing project if one exists. Otherwise scaffold:

```
project/
├── public/
│   ├── mockup-iphone.png
│   ├── mockup-android-phone.png
│   ├── app-icon.png
│   ├── screenshots/
│   └── screenshots-android/
├── src/app/
│   ├── layout.tsx
│   └── page.tsx
├── package.json
└── ...
```

### Package manager detection

Check for lockfiles in this order: `bun.lock` / `bun.lockb` → `pnpm-lock.yaml` → `yarn.lock` → `package-lock.json`. Use the first match. If none exist, default to `bun`.

### Dependencies

```json
{
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "html-to-image": "^1.11.11"
  },
  "devDependencies": {
    "typescript": "latest",
    "@types/react": "latest",
    "tailwindcss": "latest"
  }
}
```

## Step 3: Build the Generator Page

The entire generator lives in a **single `page.tsx`**.

### Architecture

```tsx
// src/app/page.tsx — complete screenshot generator

// 1. DEVICE CONFIGS — all device dimensions in one place
const DEVICE_CONFIGS = {
  "iphone-6.9": { width: 1320, height: 2868, category: "ios" },
  "iphone-6.5": { width: 1284, height: 2778, category: "ios" },
  "iphone-6.3": { width: 1206, height: 2622, category: "ios" },
  "iphone-6.1": { width: 1125, height: 2436, category: "ios" },
  "ipad-13":    { width: 2064, height: 2752, category: "ios" },
  "ipad-11":    { width: 1668, height: 2388, category: "ios" },
  "android-phone":      { width: 1080, height: 1920, category: "android" },
  "android-phone-hd":   { width: 1440, height: 2560, category: "android" },
  "android-tablet-7":   { width: 1200, height: 1920, category: "android" },
  "android-tablet-7-l": { width: 1920, height: 1200, category: "android" },
  "android-tablet-10":  { width: 1600, height: 2560, category: "android" },
  "android-tablet-10-l":{ width: 2560, height: 1600, category: "android" },
  "feature-graphic":    { width: 1024, height: 500,  category: "android" },
} as const;

// 2. THEME PRESETS — design tokens for reusable art direction
// 3. COPY DICTIONARY — per-locale headline/subhead for each slide
// 4. SLIDE COMPONENTS — each slide is a self-contained component
// 5. EXPORT LOGIC — html-to-image at exact device resolution
// 6. UI — tabs for device, locale, theme; click-to-export
```

### Critical design rules

1. **One idea per slide.** The headline communicates that idea. The phone screenshot proves it.
2. **Headlines follow the one-second rule.** Readable at App Store thumbnail size.
3. **Adjacent slides must use different layouts.** Vary phone position, background, text alignment.
4. **The first slide is the hero.** It sells the single strongest user benefit.
5. **Decorative elements support, never compete.**
6. **The phone mockup must show a real screenshot, not placeholder UI.**
7. **The phone mockup must be prominently visible on every slide** (roughly 50-65% height).

### Export Logic

```tsx
import { toPng } from "html-to-image";

async function exportSlide(slideRef: HTMLDivElement, device: DeviceConfig, filename: string) {
  const dataUrl = await toPng(slideRef, {
    width: device.width,
    height: device.height,
    pixelRatio: 1,
    cacheBust: true,
  });
  const link = document.createElement("a");
  link.download = filename;
  link.href = dataUrl;
  link.click();
}
```

### Multi-device export matrix

- **iOS**: Export at 6.9", 6.5", 6.3", 6.1" (and iPad if requested)
- **Android**: Export at phone, phone-hd, tablet-7, tablet-10, feature-graphic
- Design at the largest size first, then scale down.
- Feature graphics (1024×500): no phone mockup, just app icon + headline + accent background.
- Bulk export: `{locale}-{slide}-{device}.png`

## Apple Required Sizes (iOS)

| Display | Resolution |
|---------|-----------|
| 6.9" Super Retina (iPhone 16 Pro Max) | 1320 × 2868 |
| 6.5" Super Retina (iPhone 14 Plus) | 1284 × 2778 |
| 6.3" Super Retina (iPhone 16 Pro) | 1206 × 2622 |
| 6.1" Super Retina (iPhone 14) | 1125 × 2436 |
| 13" iPad | 2064 × 2752 |
| 11" iPad | 1668 × 2388 |

## Google Play Required Sizes (Android)

| Asset | Resolution | Notes |
|-------|-----------|-------|
| Phone screenshot (min) | 1080 × 1920 | 16:9 portrait |
| Phone screenshot (recommended) | 1440 × 2560 | Higher quality |
| 7" tablet | 1200 × 1920 or 1920 × 1200 | |
| 10" tablet | 1600 × 2560 or 2560 × 1600 | |
| Feature graphic | 1024 × 500 | Required, no transparency |
