# [CLAUDE.md](http://CLAUDE.md) — Project Flash

## Project

Project Flash is a Chrome extension for spaced repetition flashcards. Local-first, server-optional. The extension must be fully functional offline — sync and AI are paid enhancements, not requirements.

## Tech Stack

- **Framework:** WXT (not @crxjs/vite-plugin — it's abandoned and breaks on Vite 5+)
- **UI:** React 18 + TypeScript (strict mode)
- **Styling:** Tailwind CSS
- **State:** React context + useReducer (no Redux)
- **Storage:** chrome.storage.local with typed, validated wrappers
- **Backend (post-MVP):** Supabase only — Auth, Postgres, Edge Functions. No custom server.
- **Payments:** Stripe via Supabase Edge Function webhooks
- **AI:** Gemini 2.0 Flash via Supabase Edge Function (key never exposed to client)
- **Testing:** Vitest (unit), Playwright (E2E with extension loading)

## Build & Run

```other
npm run dev       # WXT dev server with HMR
npm run build     # Production build → dist/
npx vitest run    # Unit tests
```

Load unpacked extension from `dist/` in `chrome://extensions`.

## Project Structure

```other
src/
  background/
    service-worker.ts    # Message router, alarms, startup trigger
    storage.ts           # Typed chrome.storage.local wrappers (validated)
    sync.ts              # Post-MVP: sync engine
    migration.ts         # Schema version migrations
  popup/
    App.tsx              # Shell: bottom nav, tab routing, dark theme
    pages/
      StudySession.tsx   # Core study loop (accepts optional deckId)
      CreateCard.tsx     # Card creation form with inline deck creation
      DeckList.tsx       # Deck grid with counts
      DeckDetail.tsx     # Card list, search/sort/filter, deck-scoped study
      Settings.tsx       # Trigger config, stats, export/import, auth (post-MVP)
      AIGenerate.tsx     # Post-MVP: AI card generation (3 input modes)
    components/          # Shared UI components (CardFlip, RatingButtons, etc.)
  fullscreen/
    FocusMode.tsx        # Full-viewport study with keyboard shortcuts
    fullscreen.html      # Entry point registered in WXT config
  shared/
    types.ts             # All TypeScript interfaces and type aliases
    constants.ts         # SESSION_LIMIT, DECK_COLORS, DEFAULT_EASE, etc.
    srs-engine.ts        # Pure function: computeNextReview(card, rating)
    messages.ts          # Discriminated union message types + sendMessage helper
    validators.ts        # validateCard, validateDeck, sanitizeImportData
    auth.ts              # Post-MVP: token management
    page-extractor.ts    # Post-MVP: extract page content for AI generation
```

## Entry Points (WXT Config)

| Entry      | Type          | File                             |
| ---------- | ------------- | -------------------------------- |
| Popup      | popup         | src/popup/App.tsx                |
| Background | background    | src/background/service-worker.ts |
| Fullscreen | unlisted-page | src/fullscreen/fullscreen.html   |

No content script in MVP. If added later, it must use React (same stack), not vanilla TS or Shadow DOM.

## Manifest V3 Permissions

MVP: `storage`, `alarms`, `activeTab`

Post-MVP additions only: `identity` (for Google OAuth), `scripting` (for page content extraction)

Do NOT add: `<all_urls>`, `notifications`, `tabs` (unless specifically needed with justification).

## Conventions

### Types

- All interfaces and types live in `src/shared/types.ts`. No inline type definitions in components.
- Use `number` (unix ms) for all timestamps, never `Date` objects (they don't serialize to chrome.storage).

### Storage

- Every write operation validates data through `validators.ts` before saving.
- Storage functions return `{ data, error }` result objects, never throw, never return silent empty arrays.
- Pattern:

```typescript
type StorageResult<T> = { data: T; error: null } | { data: null; error: string };
```

- Callers must handle the error case. Components show error states to users, not blank screens.

### Messages

- All cross-context communication goes through `chrome.runtime.sendMessage` → background service worker.
- Messages use a discriminated union on `type` field. Every message type has a mapped response type.
- `sendMessage` helper includes a 5-second timeout and wraps errors.
- Content scripts (if added later) NEVER call chrome.storage directly — they message the background.

### SRS Engine

- `computeNextReview` is a pure function in `src/shared/srs-engine.ts` (not in `background/`).

Zero side effects, zero Chrome API calls. Takes a Card and Rating, returns a Partial.

- This function must have comprehensive unit tests. If you change the algorithm, update the tests.

### Components

- Study logic (card display, flip, rating) lives in shared components under `src/popup/components/`.
- Both `StudySession.tsx` (popup) and `FocusMode.tsx` (fullscreen) import from these shared components.
- Never duplicate study UI code between popup and fullscreen.

### Styling

- Dark theme only. Colors: background #1a1a2e, card surface #16213e, accent #0f3460, highlight #00b4d8.
- Popup dimensions: exactly 380×540px. Nothing may overflow.
- All interactive elements: minimum 44px touch target.
- Use Tailwind utilities only. No custom CSS files unless absolutely necessary.
- No emoji in the UI.

### Error Handling

- Every async function has try/catch.
- Storage errors surface to users via error state in components (red text + retry button).
- Never `console.error` and move on silently. If it's worth logging, it's worth showing.
- React error boundaries wrap each page component.

### Input Sanitization

- Card question/answer: trim whitespace, enforce max length (question: 500 chars, answer: 2000 chars).
- Escape HTML entities in card content before rendering (prevent XSS, especially in fullscreen/overlay).
- Import data: validate every record through `validators.ts`, skip invalid records, report count of skipped.

### Testing

- SRS engine: comprehensive unit tests (Vitest). Cover edge cases around ease floor, interval ordering.
- Storage layer: unit tests with mocked chrome.storage.
- Message pipeline: integration test that sends a message and verifies the response.
- After every prompt: manually load extension and verify the change works in the browser.

## Architecture Rules

1. **One rendering stack.** React everywhere. No vanilla TS components, no Shadow DOM, no second framework.
2. **Local-first.** Every feature works with zero network. Sync and AI enhance but never gate core functionality.
3. **No custom server.** Backend = Supabase (Auth + Postgres + Edge Functions). If it can't be done with Supabase, reconsider whether it needs to exist.
4. **Last-write-wins sync.** Conflict resolution on whole card entity by `updatedAt` timestamp. No field-level merge (it creates Frankenstein records with SRS state).
5. **Validate on write, sanitize on render.** Data integrity is enforced at the storage layer. XSS prevention is enforced at the component layer.
6. **Fail loudly.** Errors surface to users with actionable messages. Silent failures are bugs.

## Phase Checklist

- [ ] Phase 0: WXT scaffolding, builds, loads in Chrome
- [ ] Phase 1: Types, SRS engine (tested), validators, storage, messages
- [ ] Phase 2: Study session, card creation, popup shell
- [ ] Phase 3: Deck list, deck detail, deck-scoped study
- [ ] Phase 4: Fullscreen study, keyboard shortcuts, startup/scheduled triggers
- [ ] Phase 5: Settings, trigger config, export/import, simple text stats
- [ ] **MVP SHIPPED**
- [ ] Phase 6: Supabase auth (Google OAuth from extension)
- [ ] Phase 7: Stripe subscription via Edge Functions
- [ ] Phase 8: AI card generation (3 input modes: page, paste, topic)
- [ ] Phase 9: Cross-device sync (LWW, pending queue, sync lock)
- [ ] Phase 10: Migration framework, visual polish, Chrome Web Store prep

## Post-MVP: Sync Design Notes

When implementing Phase 9, follow these rules:

- Device ID: generated on first install via crypto.randomUUID(), stored permanently.
- Every storage mutation appends to `pendingChanges` array in chrome.storage.local.
- No queue compaction — process FIFO, clear on successful push. Compaction has race conditions.
- Sync cycle acquires an in-memory lock to prevent concurrent cycles.
- Push → Pull → Merge → Write (single batch) → Update cursor.
- Soft deletes always win over updates.
- Sync triggers: on sign-in (full), every 5 min (incremental), manual button.

## Post-MVP: AI Design Notes

When implementing Phase 8:

- Gemini API key is a Supabase secret, never in client code or chrome.storage.
- Three input modes: current page (via chrome.scripting.executeScript), paste text, topic string.
- Rate limit: 50/day per user, tracked in user_profiles table, resets daily.
- No "bulk edit" chat bar in v1. Ship without it, add only if users request.

## Gotchas

- `chrome.storage.local` has a ~10MB limit per extension. Monitor usage if card count grows large.
- Service workers can be killed by Chrome at any time. Never hold state in service worker memory that isn't also in chrome.storage.
- `chrome.alarms` minimum interval is 1 minute in production (can be lower in dev).
- `chrome.identity.launchWebAuthFlow` needs the extension's redirect URL registered in Google Cloud Console and Supabase auth providers.
- WXT dev mode uses a different extension ID than production. Test auth flows in production builds too.
- Popup closes when user clicks outside it. All state must be in chrome.storage or React context that re-fetches on mount. Never assume popup stays open.

?descriptionFromFileType=function+toLocaleUpperCase()+{+[native+code]+}+File&mimeType=application/octet-stream&fileName=CLAUDE.md+—+Project+Flash.md&fileType=undefined&fileExtension=md