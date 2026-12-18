# Creators.app — Purple Merit Assessment

A full-stack Next.js (App Router) and Tailwind CSS implementation of the Creators.app Figma prototype, covering onboarding, authentication with fallback/error states, profile setup with photo cropping, live website preview customization, and the creator bookings & availability dashboard.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS
- **Language:** JavaScript / TypeScript (`.jsx` / `.tsx`)
- **State Persistence:** Client-side React state & `localStorage` (for logged-in user details)

---

## Test Credentials & Validation Rules

Because this prototype uses client-side mock validation instead of a live database, use the values below to test every happy path and error/fallback state.

### 1. Email Login & Sign Up (`components/AuthModal.jsx`)

| Flow                         | Input                                                          | Expected Behavior                                                                                                         |
| :--------------------------- | :------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| **Invalid Email Error**      | `aanya.kapoor` (missing `@` / domain)                          | Shows red border + `Please enter a valid email address.`                                                                  |
| **Existing Account (Login)** | `aanya@example.com`                                            | Opens the **Enter your password** screen                                                                                  |
| **Incorrect Password Error** | Any password other than `Password@123`                         | Shows red border + `Incorrect password. Try again or reset it.`                                                           |
| **Valid Login Password**     | `Password@123`                                                 | Completes login and opens **Complete your profile**                                                                       |
| **New Account (Sign Up)**    | Any other valid email (e.g. `new.creator@example.com`)         | Opens the **Create a password** screen                                                                                    |
| **Weak Password Error**      | e.g. `weak123`                                                 | Shows red border + `Password must be 8+ characters and include a letter, a number, and a symbol.` (button stays disabled) |
| **Valid New Password**       | 8+ chars with a letter, number, & symbol (e.g. `Creator@2026`) | Enables **Create Account** button                                                                                         |

### 2. Mobile Number & OTP Verification (`components/AuthModal.jsx`)

| Flow                    | Input                                                                           | Expected Behavior                                                     |
| :---------------------- | :------------------------------------------------------------------------------ | :-------------------------------------------------------------------- |
| **Mobile Entry**        | Click **Use Mobile Number** and enter any phone number (e.g. `+91 98765 43210`) | Opens the 6-digit OTP verification screen with a 30s resend countdown |
| **Incorrect OTP Error** | Any 6-digit code other than `123456`                                            | Turns all 6 input borders red + `That code didn't match. Try again.`  |
| **Valid OTP**           | `123456`                                                                        | Completes verification and opens **Complete your profile**            |

### 3. Profile Completion & Username Check (`components/ProfileModal.jsx`)

| Flow                          | Input                                                        | Expected Behavior                                                                                                         |
| :---------------------------- | :----------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| **Photo Required Error**      | Fill Name & Username, leave avatar empty, click **Continue** | Red ring around avatar + `A profile photo is required`                                                                    |
| **Invalid File / Size Error** | Upload a non-PNG/JPG file or an image larger than 5MB        | Red ring around avatar + `This file is too large. Please use a PNG or JPG under 5MB.`                                     |
| **Photo Crop Modal**          | Upload any PNG/JPG under 5MB                                 | Opens **Crop your photo** with drag-to-pan, zoom slider, **Cancel**, and **Save Photo**                                   |
| **Username Taken Error**      | `aanya`                                                      | Shows red border + `This username is already taken.` + clickable suggestion chips (`aanya.kapoor`, `aanya_k`, `itsaanya`) |
| **Available Username**        | Any other username (e.g. `aanya.kapoor`, `aanya_k`)          | Updates live preview (`creators.app/<username>`) and proceeds to **Here's your website**                                  |

---

## App Routes

- `/` — Public landing page, Auth modal, Profile completion + Photo crop, and Website preview customizer
- `/dashboard` — Dashboard Home placeholder view
- `/dashboard/bookings` — Bookings intro (**C0**), active requests & upcoming calls (**C48** / **C50**), View Details side panel (**C23**), Decline modal (**C32** toast with Undo), and **Cancel all upcoming calls**
- `/dashboard/bookings/availability` — Weekly hours editor (**C5**), inline add hours (**C25**), copy hours popover (**C26** / **C26b**), unavailable days modal with conflict warning (**C27**), save toast (**C40** / **C40b**), and unsaved-changes guard modals (**C41** / **C42**)
- `/dashboard/[section]` — Clean placeholder pages for remaining sidebar links (`Messages`, `Analytics`, `Brands & Work`, `DM Automation`, `Scheduling Posts`, `Wallet & Earnings`, `Learn & Earn`)

## Running Locally

```bash
npm install
npm run dev
```
