# Project memory

## Product intent & audience

- **Sanasto9** by Zehradgnozby Ux — vocabulary/word-learning app (Finnish "sanasto" = vocabulary list), Vite + React, running via Bolt/StackBlitz.
- App includes a game list, playable game sessions, a settings screen, listening settings, signup/account creation, and an onboarding/repair flow.
- Backend: remote Supabase server + database; server URL and anon key are embedded in app code (`src/lib/supabase.ts`), verified healthy.
- User communicates in Turkish; assistant responds in Turkish.
- User frequently transfers the project Bolt → GitHub → a new Bolt account, so cross-account portability is a core requirement.

## Brand personality & voice

- Not yet explicitly established; awaiting further design requests.
- User values non-breaking fixes ("değiştirmeden ve bozmadan") and clear root-cause explanations; also values avoiding wasted tokens on repeat debugging.

## Visual design & UX direction

- App shell: **top header bar** + **bottom navigation** on normal pages; both fully hidden during active game sessions for immersion, restored on completion/exit.
- "Listeler ve kelimeler" menu: **"Tüm Kelimeler"** and **"Favoriler"** cards have icons moved to the left of the title (above the title line) and reduced vertical height to match the thickness of other word-list cards; their widths, colors, and other cards' styling are untouched.
- Login screen has a **"Bağlantıyı test et"** button that self-diagnoses mismatched server URL/key with an actionable message.
- A **repair (onarım) button** appears only when a service worker controls the page; `index.html` has a startup script for SW/cache cleanup.
- Writing games show blue/green feedback flashes that auto-fade shortly.

## Decisions, constraints & rationale

- Stack: **Vite + React**, Tailwind CSS, Lucide React icons, JSX, `@/` path alias → `src/`. No additional UI packages (per `.bolt/prompt`).
- **"Failed to fetch" root cause (resolved):** `.env`-based Supabase URL/key don't transfer via GitHub, so bundles got `void 0`. Fix: values embedded in app code (browser-safe anon key), matched to the current project. Ready-to-paste fix message for new Bolt accounts is stored in the project's transfer guide; note new account = new database project, so old data doesn't auto-transfer.
- **Listening settings persistence:** speed/voice choices are saved and restored across app restarts; they only change when the user changes them.
- **Listening settings apply globally:** pronunciation speed/voice from listening settings is used in **all** games, not just word cards and listening games (e.g. 0.5 speed applies app-wide).
- Builds verified after changes; hard refresh (Ctrl+Shift+R) may be needed after cache issues.

## Open questions & assumptions

- Full feature set beyond games, settings, signup unconfirmed; app UI language is Turkish (user's language), name is Finnish-derived.
- No explicit brand/design preferences yet beyond specific card adjustments.
- Service worker residue may still surface; repair button unverified in practice.
- Assumption: user will keep the transfer guide updated if server URL/key ever change; guide effectiveness on a fresh account untested.