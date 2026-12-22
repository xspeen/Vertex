# Vertex — Trading Platform

The complete Vertex trading platform design, deployed as a live website: splash screen, landing page, home with rolling balance, trade screen, markets, wallet drawers, trading history, bot trading, profile, custom notifications, currency identity, and the full capsule design system.

**Live site:** https://xspeen.github.io/Vertex/

## What is inside

- `index.html` — the site shell: a fast, 60fps slide viewer with keyboard arrows, swipe, and a grid overview
- `slides/slide_01.html` ... `slide_20.html` — every screen of the platform, built with the Vertex design language
- `slides/global.css` — design tokens: colors, typography, pill and phone-mockup primitives

## The platform

Splash · Landing · Home (rolling odometer balance) · Trade (live chart, Buy / Sell, amount, volatility, hold-to-confirm) · Markets (metals, energies, FX, indices, stocks, crypto) · Wallet (deposit, withdraw, swap, hold — clean drawers) · History · Bot trading (guardrails, backtests, kill switch) · Profile (themes, notification preferences) · Notifications (custom toast capsules — no emojis, no browser alerts)

## Design system

| Token | Value |
|---|---|
| Background | `#000000` |
| Card | `#15171b` |
| Navy sections | `#081022` |
| Accent blue | `#3b82f6` |
| Market up | `#30c976` |
| Market down | `#ff5a52` |
| Muted text | `#969ba5` |
| Typography | Manrope, tabular numerals for all amounts |

Every control is a capsule: 99px radius, frosted glass, spring easing, GPU-only animations (transform and opacity) for a locked 60fps.

## Notes

- All prices and balances are simulated. No real money moves.
- The UI is backend-ready: auth, market data, orders, wallet, history and bot engine are clean seams for a real API.
- No emojis anywhere. Icons are Material Icons only.
