# Wishday

Wishday is a social birthday and wishlist tracker. The V3 UI is a [Flet](https://flet.dev) app, with one canonical implementation in `src/wishday`.

> **Status:** In development · **Platforms:** Android / iOS · **Free with ads, no paywalls**

---

## 📖 About

Wishday helps you remember the birthdays that matter and share wishlists with the people you care about. Add friends by email or from your contacts, see their upcoming birthdays, and claim gifts from their wishlist without ever editing their list.

Everything is unlocked for everyone — unlimited birthday and event lists, wedding lists, and gift tracking. The app is supported by ads (AdMob). Optional subscriptions or premium plans may be introduced in future updates.

---

## ✨ Features

- 🎂 **Birthday tracking** — flexible date entry (`Dec 25`, `December 25`, `MM-DD`, `YYYY-MM-DD`), correct Feb 29 handling.
- 🎁 **Shared wishlists** — accepted friends can view each other's lists; gift claims are stored per claimer, so claiming never edits the owner's list.
- 👥 **Real accounts** — email one-time-code sign-in, friend requests, and automatic friend-update polling (no codes, URLs, or "Sync now" button).
- 📇 **Find friends from contacts** — match phone numbers and emails against Wishday accounts with permission.
- 📱 **WhatsApp-style phone field** — searchable country picker with flags; paste an international number and the country is selected automatically.
- 🔔 **Birthday push notifications** — Firebase Cloud Messaging with daily scheduling, missed-reminder catch-up, and friend-request alerts.
- 🔒 **Privacy-minded** — profile photos stay on the device; contact lookups send only normalized values and are never shown to other users; invite QR codes contain only an opaque code.

---

## 📸 Screenshots

| Home | Friends | Wishlist |
|------|---------|----------|
| ![Home](docs/screenshots/home.png) | ![Friends](docs/screenshots/friends.png) | ![Wishlist](docs/screenshots/wishlist.png) |

*(Replace with your own screenshots, or delete this section until you have them.)*

---

## 🛠 Tech stack

- **UI:** Flet (Python)
- **Backend:** Supabase (Auth, Postgres, Edge Functions)
- **Notifications:** Firebase Cloud Messaging
- **Ads:** AdMob via a Flet Flutter extension

---

## 📁 Project layout

- `src/wishday/ui.py` — Flet views and interactions
- `src/wishday/model.py` — UI-independent date parsing, birthday math, storage and business logic
- `src/wishday/__main__.py` — packaged app entry point
- `src/wishday/billing.py` — free-only configuration and ads setup
- `src/wishday/store_service.py` — Flet bridge to the native ads extension
- `extension/wishday_store/` — Flet Flutter extension wrapping AdMob
- `tests/` — pytest tests for date logic, storage, ads configuration and migrations

The root `flet_app.py` is a development launcher that points to the packaged `src/wishday` code.

---

## 🚀 Running locally

With Flet installed in your environment:

```powershell
python flet_app.py
# or
flet run src/wishday
