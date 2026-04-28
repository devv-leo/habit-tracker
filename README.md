# Habit Tracker PWA

A Progressive Web App for tracking daily habits with offline support and installable features, built strictly from this [Technical Requirements Document](https://docs.google.com/document/d/1Gp2_0pZWWnQbLc6zLS1U4wI6kO8DCC07Ea5JFjOYXlI/edit?tab=t.0#heading=h.ng83bkry08h9).

**Features:** Sign up, login, create/edit/delete habits, mark complete, track streaks, offline-capable, installable

---

## Quick Start

```bash
# Install
npm install

# Dev
npm run dev
# Visit http://localhost:3000

# Test
npm run test:unit
npm run test:integration
npm run test:e2e

# Build & Deploy
npm run build
npm run start
```

---

## Structure

```
src/
├── app/              # Pages & routes
├── components/       # React components
├── lib/              # Utilities & functions
├── types/            # TypeScript types
public/
├── manifest.json     # PWA config
├── sw.js             # Service worker
└── icons/            # App icons
tests/               # Unit, integration, e2e tests
```

---

## Local Persistence Structure

All data persists locally in **browser localStorage** with three storage buckets:

### **Storage Keys**

| Key | Purpose | Structure |
|-----|---------|-----------|
| `habit-tracker-users` | Array of user accounts | `[{ id, email, password, createdAt }, ...]` |
| `habit-tracker-session` | Current logged-in user | `{ userId, email }` or `null` |
| `habit-tracker-habits` | All habits across all users | `[{ id, userId, name, description, frequency, createdAt, completions }, ...]` |

### **Data Shapes**

**User Object:**
```javascript
{
  id: string;                    // UUID
  email: string;                 // User email (must be unique)
  password: string;              // Plain text (NO hashing for this stage)
  createdAt: string;             // ISO timestamp
}
```

**Session Object:**
```javascript
{
  userId: string;                // Currently logged-in user ID
  email: string;                 // User email for reference
}
// OR null when logged out
```

**Habit Object:**
```javascript
{
  id: string;                    // UUID
  userId: string;                // Owner of habit
  name: string;                  // Habit name (max 60 chars)
  description: string;           // Optional description
  frequency: 'daily';            // Only 'daily' supported
  createdAt: string;             // ISO timestamp
  completions: string[];         // Array of YYYY-MM-DD dates
}
```

### **Persistence Behavior**

- **Session Persistence:** Session is checked on app boot (route `/`). If valid, user bypasses login and lands on `/dashboard`
- **Habit Persistence:** All habits are filtered by `userId` on dashboard load, ensuring users only see their own habits
- **Completion Tracking:** Completion dates are stored as unique ISO strings (YYYY-MM-DD format) in the `completions` array, preventing duplicates
- **No Backend:** All data is stored client-side only. Closing browser cache does not clear localStorage

---

## PWA Support Implementation

The app is installable on mobile and desktop and works offline after first load.

### **Configuration Files**

**manifest.json** (`public/manifest.json`):
- Defines app metadata (name, icons, theme colors)
- Tells browsers how to display app when installed
- Includes 192px and 512px icons for different devices
- Sets `display: "standalone"` for fullscreen app experience

**Service Worker** (`public/sw.js`):
- Caches app shell on first load (routes: `/`, `/login`, `/signup`, `/dashboard`)
- Intercepts network requests via `fetch` events
- Returns cached assets when available
- Falls back to network if cache miss
- Handles offline gracefully: serves cached `/` for navigation requests when offline

### **Registration Flow**

1. **Build Time:** Next.js serves `manifest.json` and `sw.js` from `public/`
2. **Runtime:** On page load, `src/app/layout.tsx` registers service worker:
   ```javascript
   navigator.serviceWorker.register('/sw.js')  // Production only
   ```
3. **Install:** Browser prompts "Add to Home Screen" / app install icon appears
4. **Activation:** Service worker caches app shell on first visit
5. **Offline:** On subsequent visits without network, cached shell loads immediately

### **Browser Support**

- **Desktop:** Chrome, Edge, Firefox (click install icon)
- **Mobile iOS:** Share menu → "Add to Home Screen" (PWA mode)
- **Mobile Android:** Chrome prompts "Install app" or access via menu

---

## Trade-offs & Limitations

### **Why localStorage Only?**

- **Focus:** Front-end technical discipline and testability
- **Scope:** Habit Tracker is a learning project, not production
- **Determinism:** localStorage is synchronous and predictable for testing

### **Current Limitations**

| Limitation | Reason | Impact |
|-----------|--------|--------|
| **No backend** | Front-end focus | Data isolated to one device; no sync across devices |
| **Plain-text passwords** | Simplified auth for Stage 3 | Security risk if exposed; never use this pattern in production |
| **No database** | Scope constraint | Max data limited to browser storage quota (~5-10MB) |
| **Client-side only** | Front-end stage | No data persistence if user clears browser data |
| **No real-time sync** | Front-end project | No multi-user collaboration or live updates |
| **Single device** | localStorage boundary | User habits don't follow them across devices/browsers |

### **Offline Behavior**

- **First Visit:** Network required to download app shell
- **Subsequent Visits:** App works offline after first load (cached)
- **Offline Data Edits:** Changes made offline are saved to localStorage and persist when online again
- **No Server Sync:** Offline changes do NOT sync to any backend (there is none)

### **PWA Limitations**

- Service worker only caches what's in `ASSETS_TO_CACHE` (4 routes + manifest + icons)
- Dynamic API calls are not cached (N/A here, no API)
- Uninstalling app deletes all data (browser default)
- No cross-browser sync (PWA isolated to browser)

---

## Test Suite & Coverage Map

The test suite verifies all required behaviors from the TRD. Each test file maps to specific features:

### **Unit Tests** (`tests/unit/`)

| File | Describe Block | Tests | Behavior Verified |
|------|---|---|---|
| **slug.test.ts** | `getHabitSlug` | 3 | Habit names convert to URL-safe slugs (lowercase, hyphenated, no special chars) |
| **validators.test.ts** | `validateHabitName` | 3 | Habit names validated: required, max 60 chars, trimmed |
| **streaks.test.ts** | `calculateCurrentStreak` | 5 | Streak calculation: today required, consecutive days only, duplicates ignored |
| **habits.test.ts** | `toggleHabitCompletion` | 4 | Completion toggle: add/remove dates, immutable original, no duplicates |

**Coverage:** 80%+ line coverage required for `src/lib/`

### **Integration Tests** (`tests/integration/`)

| File | Describe Block | Tests | Behavior Verified |
|------|---|---|---|
| **auth-flow.test.tsx** | `auth flow` | 4 | Signup creates session, duplicate email rejected, login validates credentials, error messages shown |
| **habit-form.test.tsx** | `habit form` | 5 | Form validation, habit creation, edit preserves immutable fields, delete requires confirmation, completion updates streak |

**Framework:** React Testing Library + Vitest (component/integration level)

### **End-to-End Tests** (`tests/e2e/`)

| File | Describe Block | Tests | Behavior Verified |
|---|---|---|---|
| **app.spec.ts** | `Habit Tracker app` | 10 | Full user flows: splash → redirect, auth (signup/login/logout), habit CRUD, streak updates, persistence, offline load |

**Framework:** Playwright (browser automation, real interactions)

### **Test Command Reference**

```bash
npm run test:unit        # Unit tests + coverage report
npm run test:integration # Component tests
npm run test:e2e         # End-to-end browser tests (Playwright)
npm run test             # All tests combined
```

---

## PWA Installation

**Desktop:** Click install icon → App launches fullscreen  
**Mobile:** Share menu → Add to Home Screen → Launches fullscreen

Works offline after first load (cached by service worker).

---

## Key Functions

- `getHabitSlug(name)` — Converts "Drink Water" → "drink-water"
- `validateHabitName(name)` — Validates habit names (max 60 chars)
- `calculateCurrentStreak(completions)` — Counts consecutive days
- `toggleHabitCompletion(habit, date)` — Marks habit done/undone

---

## Auth

**Signup:** Email + password → creates user + session → /dashboard  
**Login:** Email + password → creates session → /dashboard  
**Logout:** Clears session → /login

---

## Routes

| Route | Purpose |
|-------|---------|
| `/` | Splash screen (redirects to /login or /dashboard) |
| `/signup` | Create account |
| `/login` | Sign in |
| `/dashboard` | Main app (protected, shows your habits) |

---

## Habits CRUD

**Create:** Click "Create Habit" → Fill form → Save  
**Read:** See all your habits on dashboard  
**Update:** Click Edit → Change name/description → Update  
**Delete:** Click Delete → Confirm → Gone

---

## Streak Calculation

```
No completions → 0
Today completed → 1
Today + yesterday → 2
Yesterday (not today) → 0
```

---

## Deploy to Vercel

```bash
git push
# Auto-deploys when pushed to main
```

Or manual:
```bash
npm run build
vercel
```

---

## Scripts

```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "test:unit": "vitest run --coverage",
  "test:integration": "vitest run",
  "test:e2e": "playwright test",
  "test": "npm run test:unit && npm run test:integration && npm run test:e2e"
}
```

---

## Types

```typescript
// User
{ id: string; email: string; password: string; createdAt: string }

// Session
{ userId: string; email: string }

// Habit
{
  id: string;
  userId: string;
  name: string;
  description: string;
  frequency: 'daily';
  createdAt: string;
  completions: string[]; // ["2024-04-23", "2024-04-22"]
}
```

---

## Troubleshooting

**App won't start?**
```bash
rm -rf node_modules .next
npm install
npm run dev
```

**localStorage missing?** → Check DevTools → Application → Local Storage

**Tests failing?** → Check test file syntax, run with `--reporter=verbose`

**Service worker not working?** → DevTools → Application → Service Workers → Unregister & refresh
