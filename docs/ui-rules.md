# UI, UX & Copywriting Rules — Smart Waste Bin Company Platform

Follow these rules strictly for all frontend, styling, layout, 3D canvas, camera overlay, and UI copy work. Every interface element must look deliberate, industrial, and human-crafted.

## 1. Color, Surfaces & Visual Restraint
- **No pure `#FFFFFF` backgrounds:** Use a dark slate/graphite surface hierarchy (or warm off-white neutral if light mode is requested) with clear tonal contrast and crisp 1px structural borders.
- **Banned palettes:** Never use purple-and-black themes, harsh gradients, rainbow coloring, neon glows, or generic pastel palettes. Use one deliberate brand accent color (e.g., muted industrial emerald or slate-teal) reserved strictly for primary actions.
- **Strict semantic colors (never uniform gray or decorative colors):**
  - **Bin States (Badges, Status Rings & 3D Feedback):**
    - `ACTIVE`: Green
    - `SERVICE_UNLOCKED` (Bag Swap): Cyan / Blue
    - `80–99% Warning`: Amber
    - `FULL_SHUTDOWN` (100% Auto-Lock): Red
    - `MANUALLY_OFF`: Muted Slate / Gray
  - **4 Waste Categories (3D Quarter Wedges, Fill Bars, Bounding Boxes & Tags):**
    - `BIODEGRADABLE`: Emerald Green
    - `NON_BIODEGRADABLE`: Steel Blue
    - `METAL`: Amber Gold
    - `NON_SEGREGATABLE`: Crimson Red
- **Banned visual gimmicks:** Never use:
  - Drop shadows on cards, tables, modals, or HUD panels (rely on 1px borders, spacing, and subtle surface shifts)
  - Liquid glass / frosted glassmorphism (including tooltips over the 3D bin or overlays on the live webcam feed; use flat, high-opacity dark surfaces with crisp borders)
  - Radial glow orbs, neon halos around the 3D bin, or blurred background blobs
  - Dot-grid background patterns
  - Colored left accent stripes on cards, alert rows, or callouts
  - Bubbly border radii (stick to crisp, consistent `4px`–`6px` corners)

## 2. Typography & Iconography
- **Banned fonts:** Never use `Inter`, `Geist`, or `Space Grotesk`.
- **Required font pairing:** Use `IBM Plex Sans` for UI text and headings, paired with `IBM Plex Mono` (with tabular numerals) for Employee IDs (`EMP-0001`), Bin IDs (`BIN-01`), fill percentages, `₹` currency values, timestamps, and confidence scores.
- **Icon discipline:** Do not use `lucide-react`. Use `@phosphor-icons/react` (regular/bold weight) or minimal custom SVGs only where icons aid scannability (3-line menu trigger, alert bell, lock, power, camera). Prefer typography over decorative icons.
- **Zero decorative symbols:** Never use emojis, sparkle icons (`✨`), checkmark bullet lists, or bouncing/sliding arrows anywhere in the UI.

## 3. Layout, Navigation & Authenticity
- **Navigation Shell:**
  - Persistent top bar with a **3-line hamburger menu** on the far left (opens a slide-out navigation drawer), current page title, **Critical Alerts Bell** (highlights 100% auto-shutdown events), and **Employee Profile Chip** on the far right (links to the Profile Page).
  - Filter drawer links, page views, and action controls strictly based on the logged-in employee's role (`Super Admin`, `Field Staff`, `AI & QA Reviewer`, `Finance Manager`).
- **Clear visual hierarchy:**
  - Never render 3 identical side-by-side feature cards or decorative bento grids.
  - **Home (`/`):** Prioritize the role-specific Needs Attention Queue and live KPIs over secondary links.
  - **Fleet (`/fleet`):** Give the interactive 3D 4-quarter circular bin the dominant viewport area, with compartment details and simulator controls docked cleanly beside it.
  - **Live Vision (`/vision`):** Give the live webcam feed and bounding-box overlay canvas primary focus, paired with a compact detection inspector panel.
- **Authentic UI only:** Never include fake CLI/terminal windows, fabricated metrics (`99.9% accuracy`, `10,000+ bins`), or fake testimonials. Clearly label any seeded or simulated records.
- **Legal links:** Include working **Terms of Service** and **Privacy Policy** links and pages in the login footer and application footer/drawer.

## 4. Buttons, Modals & Interactive States
- **1–2 words max, Verb + Object, Name the Result:** Every button must start with an action verb and name its exact outcome.
  - **Banned labels:** `OK`, `Yes`, `No`, `Submit`, `Click Here`, `Continue`, `Confirm`, `Next`, `Send`, `Ask AI`, `Magic`, `AI Generate`, and long sentences.
  - **Required labels:** `Power off`, `Power on`, `Unlock bin`, `Reset bags`, `Lock bin`, `Log drop`, `Pause feed`, `Resume feed`, `Switch model`, `Approve fix`, `Reject claim`, `Save rates`, `Update splits`, `Add staff`, `Save role`, `Revoke access`, `Sign in`, `Sign out`, `Update password`.
- **No Yes/No dialogs:** Pair `Cancel` with the specific action verb (e.g., `Cancel` + `Power off`, `Cancel` + `Reset bags`, `Cancel` + `Revoke access`), styled in destructive red for irreversible or safety-critical actions.
- **All 6 button states required:** Explicitly style and handle `default`, `hover`, `pressed`/`active`, `focused` (accessible focus ring), `loading` (inline spinner + active verb + disabled clicks), and `disabled`.
- **Loading & restrained motion:**
  - Use structural skeleton loaders for all async views (KPIs, 3D bin initialization, webcam feed, dispute snapshots, ledgers, and activity logs).
  - Keep animation strictly functional (3D carousel rotation, rising fill wedges, drawer slide). Never add card-lift hover animations, glowing borders, or bouncing elements.

## 5. UI Copywriting & Error States
- **Direct copy:** Never use `"It's not X. It's Y."` taglines. Avoid stacking em dashes in paragraphs or tooltips; write short, single-idea sentences.
- **Actionable errors:** Never display vague or user-blaming errors (`Operation failed`, `Invalid input`, `Camera error`). Always state the exact cause and fix:
  - `BIN-01 locked: Metal reached 100%. Swap bag to restore power`
  - `Camera blocked. Allow webcam permission in browser settings`
  - `Access denied. Requires Finance Manager role`
  - `User and maintenance shares must total 100%`
  - `Scrap rate must be ₹0.00 or higher`
  - `Vision timeout. Retry frame capture or switch provider`

## 6. Pre-Delivery UI Audit
Before finishing any frontend output, verify:
1. Zero banned fonts (`Inter`, `Geist`, `Space Grotesk`), `lucide-react` icons, purple gradients, drop shadows, glassmorphism, radial glows, dot grids, colored left stripes, or emojis exist.
2. All 4 bin states and 4 waste categories use consistent semantic colors across badges, 3D wedges, fill bars, and camera bounding boxes.
3. The 3-line hamburger drawer and views reflect role permissions, and the Profile Page displays Employee ID, role, zone, permissions snapshot, and personal activity log.
4. Every button is 1–2 words, avoids all banned labels, and implements all 6 interactive states; modals pair `Cancel` with specific action verbs.
5. Skeleton loaders cover all loading states, error messages state exact causes/fixes, and working Terms of Service and Privacy Policy links exist in the footer.