# Siddharth & Vartika — Digital Engagement Invitation

An interactive, animated, multilingual digital engagement invitation built with **Next.js (App Router)**, **React 19**, **Tailwind CSS v4**, and **Framer Motion**.

This README documents the architecture, features, design tokens, and file structure used in this project so it can serve as a blueprint for future event invitations (such as a **Wedding Invitation**).

---

## 1. Tech Stack

- **Framework:** Next.js `16.3.3` (App Router, TypeScript)
- **UI & Styling:** React `19.2.8`, Tailwind CSS `^4` (`@tailwindcss/postcss`), custom CSS design tokens in `src/app/globals.css`
- **Animations:** `framer-motion` (`^13.1.1`) + custom CSS keyframe animations
- **Icons:** `lucide-react` (`^1.35.0`)
- **Fonts (`next/font/google`):**
  - `Cormorant_Garamond` (`--font-cormorant`) — serif headings
  - `Great_Vibes` (`--font-great-vibes`) — calligraphic script (names & guest banner)
  - `Poppins` (`--font-poppins`) — clean body text
  - `Noto_Serif_Devanagari` (`--font-noto-devanagari`) — Hindi typography
  - `Hind_Vadodara` (`--font-noto-gujarati`) — Gujarati typography
- **Audio:** HTML5 `<audio>` player with loop & auto-play on card open (`MusicPlayer.tsx`) *(Note: `howler`, `three`, `@react-three/fiber`, and `@react-three/drei` are also present in `package.json` if 3D/advanced audio is needed)*

---

## 2. Project Structure

```text
sidd_engagement/
├── public/
│   ├── audio/
│   │   └── bollywood.mp3          # Background music track (looped)
│   ├── illustrations/
│   │   └── cover.png              # Cover screen illustration
│   ├── favicon.ico
│   └── favicon.png                # Used for favicon, Apple touch icon & OpenGraph preview
├── src/
│   ├── app/
│   │   ├── globals.css            # Design tokens, typography utilities, custom animations
│   │   ├── icon.png               # App icon
│   │   ├── layout.tsx             # Root layout, Google Fonts, SEO & OpenGraph metadata
│   │   └── page.tsx               # Main 3-stage invitation flow & page orchestration
│   ├── components/
│   │   ├── CardOpenTransition.tsx # Animated transition when opening the invitation
│   │   ├── CoverScreen.tsx        # Initial cover screen with Ganesha motif & "Tap to Open"
│   │   ├── FloatingPetals.tsx     # Ambient floating petals overlay
│   │   ├── InvitationText.tsx     # Staggered couple names & invitation copy
│   │   ├── LanguageSwitcher.tsx   # Top-right EN / HI / GU language selector
│   │   ├── MusicPlayer.tsx        # Floating music toggle with animated sound-wave bars
│   │   ├── RingScene.tsx          # Optional 3D ring scene
│   │   ├── RingsIllustration.tsx  # Illustrated engagement rings centerpiece
│   │   └── VenueDetails.tsx       # Ornate card with date, time, venue, map/calendar/WhatsApp actions
│   ├── contexts/
│   │   └── LanguageContext.tsx    # i18n context (`en`, `hi`, `gu`) with `{var}` interpolation
│   └── locales/
│       ├── en.json                # English strings
│       ├── hi.json                # Hindi strings
│       └── gu.json                # Gujarati strings
├── next.config.ts
├── package.json
└── tsconfig.json
```

---

## 3. Core Features & User Flow

### Three-Stage Experience (`src/app/page.tsx`)
The app manages a `Stage` state (`'cover' | 'opening' | 'main'`):
1. **`cover` (`CoverScreen.tsx`):**
   - Displays an auspicious Gold Ganesha SVG motif (with pre-computed sunburst rays to avoid SSR/client hydration mismatches), cover illustration, optional personalized guest greeting, and a **"Tap to Open"** trigger.
2. **`opening` (`CardOpenTransition.tsx`):**
   - Plays a brief reveal animation between the cover and the main invitation.
3. **`main`:**
   - Triggers a **confetti burst** (`ConfettiBurst`) and auto-starts the **background music** (`MusicPlayer`) after a short delay.
   - Displays a subtle **background mandala watermark** (`BackgroundMandala`), **personalized guest banner** (`GuestBanner`), **rings illustration** (`RingsIllustration`), **invitation text** (`InvitationText`), ornamental divider, and **venue details** (`VenueDetails`).
   - Shows a **scroll-down hint** (`ScrollDownHint`) that fades out once the user scrolls past `150px`.

### Guest Personalization via URL Query (`?to=`)
- Reading `?to=Guest+Name` from `window.location.search` personalizes the invitation banner (e.g., `Dear Rahul,`).
- Useful for generating custom WhatsApp invite links per guest/family.

### Multilingual Support (`src/contexts/LanguageContext.tsx`)
- Supports **English (`en`)**, **Hindi (`hi`)**, and **Gujarati (`gu`)**.
- Defaults to English on load and stores user selection in `localStorage` (`sidd_lang`).
- Supports variable interpolation in translation strings (e.g. `"dear_guest": "Dear {name},"`).
- `globals.css` defines `.font-devanagari` and `.font-gujarati` with `line-height: 1.75` and ligature/kerning settings so Indic matras never clip.

### Ambient Effects & Controls
- **Floating Petals (`FloatingPetals.tsx`):** Always visible across all stages.
- **Music Player (`MusicPlayer.tsx`):** Plays `/audio/bollywood.mp3` on loop (`volume = 0.75`), starts automatically when the card opens (gracefully handling browser autoplay restrictions), and provides a manual play/pause button with animated sound-wave bars.
- **Language Switcher (`LanguageSwitcher.tsx`):** Fixed in the top-right corner (`z-[100]`) across all stages.

---

## 4. Design System (`src/app/globals.css`)

Key CSS custom properties defined in `:root`:
- **Colors:**
  - `--color-maroon: #7a1f2b`
  - `--color-burgundy: #5c1a2b`
  - `--color-deep-maroon: #4a0f1a`
  - `--color-bg-dark: #1a0810`
  - `--color-gold: #d4af37`
  - `--color-gold-light: #f1d9a0`
  - `--color-ivory: #fff8f0`
  - `--color-blush: #f6dde3`
  - `--color-warm-white: #fdf6ec`
- **Gradients:** `--gradient-gold` (gold shimmer) and `--gradient-card` (maroon-to-dark card backdrop).

---

## 5. Checklist for Creating the Wedding Project

When starting the **Wedding Invitation** project using this same pattern:

1. **Bootstrap & Dependencies:**
   - Create a new Next.js (App Router + TypeScript + Tailwind v4) app and install `framer-motion` and `lucide-react` (plus `three`, `@react-three/fiber`, `@react-three/drei`, `howler` only if needed).
2. **Metadata & SEO (`src/app/layout.tsx`):**
   - Update `title`, `description`, `openGraph`, and `NEXT_PUBLIC_SITE_URL` for the wedding (so WhatsApp/social link previews show the right title, date, venue, and image).
   - Replace `public/favicon.ico`, `public/favicon.png`, and `src/app/icon.png`.
3. **Design Tokens & Fonts (`src/app/globals.css` & `src/app/layout.tsx`):**
   - Reuse the font setup (`Cormorant_Garamond`, `Great_Vibes`, `Poppins`, `Noto_Serif_Devanagari`, `Hind_Vadodara`) and update color variables if the wedding uses a new theme palette.
4. **Translations (`src/locales/*.json` & `src/contexts/LanguageContext.tsx`):**
   - Update `en.json`, `hi.json`, and `gu.json` with wedding copy, couple names, family names, WhatsApp share message, and event details.
   - Add keys for multiple wedding functions if needed (e.g., *Haldi*, *Mehendi*, *Sangeet*, *Wedding / Muhurat*, *Reception*).
5. **Visual & Audio Assets (`public/`):**
   - Replace `public/illustrations/cover.png` with the wedding cover artwork.
   - Replace `public/audio/bollywood.mp3` with the wedding background song.
   - Update the centerpiece component (`RingsIllustration.tsx` → wedding illustration / couple motif).
6. **Events & Venue (`src/components/VenueDetails.tsx`):**
   - Extend `VenueDetails.tsx` to support multiple event cards/timelines if the wedding spans multiple ceremonies or dates, keeping the ornate SVG frame, Google Maps link, Calendar link, and WhatsApp share button.
7. **Hydration Safety:**
   - Keep pre-computed static math constants (like `SUNBURST_RAYS` in `CoverScreen.tsx`) outside render to avoid SSR/client floating-point hydration mismatches.

---

## 6. Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Run linter
npm run lint
```

Open [http://localhost:3000](http://localhost:3000) in your browser (or test personalized guest links with `http://localhost:3000/?to=Guest+Name`).
