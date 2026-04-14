# Prototype & Design Specifications

## MVP Scope

The alpha prototype demonstrates the core value proposition: a culturally-congruent guided session experience that feels meaningfully different from Calm or Headspace.

## Core User Flow (MVP)

1. **Onboarding** (3 screens): Language preference (Gulf Arabic / English) → stress context selection (Work / Family / Health / Spiritual) → daily prayer schedule input (used for nudge timing only, not stored externally)
2. **Home Screen**: Time-of-day greeting in Arabic, today's intention (niyyah), recommended session, and daily dhikr counter
3. **Session Player**: 5–15 minute guided audio session with animated visual (expanding cherry blossom / butterfly metamorphosis motif), Arabic/English transcript, and post-session mood log
4. **Reflection Journal**: Voice or text entry, Arabic keyboard optimised, private by default
5. **Weekly Sakina Score**: Composite wellbeing indicator derived from mood logs, session completion, and self-reported stress — framed as a garden growing, not a clinical metric

## Design Specifications

### Visual Language
- **Primary palette**: Deep teal (#0A4D4A), warm sand (#F5E6C8), rose gold (#C9917A), soft white (#FAF7F2)
- **Typography**: Noto Naskh Arabic (body, Arabic), Cormorant Garamond (display, English) — both elegant, non-generic
- **Motion**: Slow, breath-paced animations. Expanding circles. Falling petals. Nothing jarring.
- **Iconography**: Custom-drawn, geometric Islamic pattern influences. No generic emoji-style icons.

### Architecture
- **Frontend**: React Native (iOS + Android parity)
- **Backend**: Node.js / Express, PostgreSQL
- **Audio**: Stored on AWS S3, streamed via CloudFront
- **Auth**: Email + optional Apple/Google SSO
- **Data residency**: Qatar and UAE AWS regions only (compliance requirement)

### Brand Guidelines
- Logo: Stylised butterfly wing forming Arabic letter 'س' (sin — for Sakina/Serenity)
- Tagline (Arabic): مسار السكينة — "The Path to Serenity"
- Tagline (English): "Stillness, rooted in who you are."
- Tone of voice: Warm, unhurried, never clinical. Speaks like a trusted friend, not a therapist.

## MVP Development Timeline
| Week | Milestone |
|------|-----------|
| 1-2  | Design system, component library, Arabic typography testing |
| 3-4  | Onboarding flow + session player (3 pilot sessions) |
| 5-6  | Home screen, journal, Sakina Score v1 |
| 7-8  | Internal QA, Arabic language review with native speakers |
| 9-10 | Closed beta: 50 GCC professionals in Doha and Dubai |
| 11-12| Iteration based on beta feedback, App Store submission |
