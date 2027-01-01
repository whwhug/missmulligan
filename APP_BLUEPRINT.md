# Miss Milligan: Master App Blueprint (Pre-Swift Spec)

This document is the single source of truth for turning the `/app/` web prototype into the native **iOS & iPadOS Swift app**. Every product, design, commercial, and growth decision agreed between Hugo and Jules is locked here so nothing is lost when moving into Xcode.

---

## 1. Brand & Art Direction

- **Identity:** Quiet 1890s British country-house luxury (Savile Row, Smythson, Asprey, De La Rue). Zero ads, zero glassmorphism, zero cartoon gamification, zero XP bars, zero AI filler copy.
- **Logotype:** Option 1 (**1890 Bookplate** tall Chiswick serif with spade and `1890`) as default.
- **Default Card Face Design:** **Smythson Silk** (airy silk-ivory stock with refined calligraphic italic courts and clean stacked legibility, paired with high-legibility Night Cards).
- **Typography:**
  - Open Deal Book & Guest Book: **Bellefair** (unified across headings, tracked uppercase headers, and tall numerals).
  - Tabletop menus & sheets: **EB Garamond / Cormorant Garamond** (with Baskerville fallback).
- **Playing Table & Ergonomics:**
  - Crisp `96px` desktop/iPad card scale with compressed vertical column overlap and unclipped `Q` tails up to 19+ cards deep.
  - **Unbroken Tabletop & Top-Right Vertical Weave Lane (Option A):** Zero drawn grid lines on the felt (both horizontal and vertical rules removed; clean `24px` strip of open cloth separates Foundations from Tableau). On desktop and iPad landscape, the 8 Foundations sit centered evenly between Stock and The Weave, and The Weave cascades full-size cards top-to-bottom in its own `20px`-separated right-hand lane with zero board jump and zero overlap. On narrow iPhone portrait, The Weave uses a compact left-fan beside Stock.
  - Blank spent Stock slot (no redundant `EMPTY` text); engraved antique oval remaining-card count on Stock back (`96`, `88`, etc.).
  - Tactile card motion + acoustic wood-panelled drawing-room foley (`AVAudioEngine` convolution reverb, wool-baize settle, stereo left-to-right deal sweep, felt-damped D-major harp chimes).
- **Five Original Rooms + Night Cards + Real Gramophone & Ambience:**
  - *The Card Room* (free default), *The Conservatory*, *Edwardian Kitchen*, *The Library*, *1898 Night Express*.
  - **Night Cards** live in their own dedicated `Cards` tab inside the calfskin menu folio and are locked to Full Edition / Club.
  - Independent `Room Ambience` (lazy-loaded 48 kHz stereo PCM WAV seamless gapless loops, 1.5s fade on switch, never fade on repeat, automatic `-6 dB` ducking when Gramophone plays) and `Gramophone` (streamed AAC tracks: Satie *Gymnopédie No. 1* free + three Chopin Nocturnes + Rachmaninoff *Piano Concerto No. 2, I* courtesy of Musopen, with `Play All` wrap-around and recording credits displayed on track rows and in `About`).

---

## 2. Gameplay Rules & Player Assist System

- **Core Rules:** Classic 1890 Mary Whitmore Jones two-deck Miss Milligan Patience (8 columns, build down alternating colour, move ordered stacks, empty columns take Kings only until Stock is spent, then **The Weave** opens for any single card or ordered stack).
- **Weave-to-Foundation Play:** The exposed front card of The Weave can be played directly onto Foundations (tap, double-tap, drag, and Hint).
- **Unlimited Undo (Free):** Always free, zero timers.
- **Hints (3 Free per Deal):**
  - 3 complimentary smart hints per deal (including 2-step Foundation/Weave lookahead).
  - Club members receive **Unlimited Hints**.
- **Purist Win (`★`):** Earned when winning a deal with `0 Undos`, `0 Hints`, and no Guided Solve.
- **Menu-Only `Check Hand` (Always Free):**
  - Never runs an intrusive tabletop idle timer. Accessed calmly inside `Menu > Game > Check Hand`.
  - Uses multi-step productive-move lookahead and preserves the Purist Seal.
  - If moves remain: replies *"There is still a way through."*
  - If exhausted: opens the calm `No Moves Remain` sheet offering **`Rewind to Last Valid Move`** (uses 1 Rewind, or unlimited for Club), `Undo Last Move (Free)`, or `Resign & Save to Deal Book`.
- **Guided Solve (`Next Move` | `Watch All` | `Take Over`):**
  - All 200 deals ship with pre-computed, solver-verified winning sequences so `Next Move` (single nudge) and `Watch All` (full walkthrough) are guaranteed accurate and instant offline.
- **Solver-Graded Difficulty (Quietly Curated, Zero Arcade Badges):**
  - Every seed in the 200-deal book and the Daily Milligan vault is mathematically proven winnable (`104/104`) by our automated solver and graded by search branching depth into three quiet tiers: **Gentle**, **Classic**, and **Formidable**.
  - **Deals 1 to 200:** Deals `1` to `3` (Free) are curated **Gentle to Classic** so new players experience a real Weave victory early on; the remaining 197 deals progress naturally across Volume I from Gentle through Classic to Formidable, keeping the Deal Book visual grid clean (showing the tier quietly on hover/detail rather than loud coloured stickers).
  - **The Daily Milligan Weekly Curve (NYT Crossword Pattern):**
    - **Monday & Tuesday:** *Gentle* (forgiving warm-up hands).
    - **Wednesday & Thursday:** *Classic* (proper mid-week Weave puzzles).
    - **Friday & Saturday:** *Formidable* (narrow keyholes, genuinely tough talking-point hands for Club members).
    - **Sunday (Free for Everyone):** *Classic* (deeply fair, satisfying weekly ritual built to encourage sharing and conversion).

---

## 3. The Open Deal Book & The Guest Book

- **Wide 50/50 Leather-Bound Open Book** (gracefully stacks on portrait iPhone).
- **Left Page:**
  - Header: `MISS MILLIGAN · VOLUME I` (Free/Full) or `THE MILLIGAN CLUB · MEMBER NO. 00001` (Club).
  - Heading: `The Deal Book` paired directly on the paper with your current die-stamped enamel medallion, Standing title, and fine underlined editorial link (`Open Guest Book →` / `Back to Deals ←`). Zero pill boxes.
  - **`The Daily Milligan` dark emerald panel:** Today's date, miniature fanned cards, `Today's Honour Roll` with tiny `20px` enamel medallions beside each name, primary action (`Join the Club` / `Play Sunday's Hand` / `Play Today's Hand` / `Play Again`), and secondary link (`Sunday free for all` or `Past Daily Archive ›`).
  - Clean 3-row ledger filter (`All Deals`, `Saved & Unfinished`, `Solved`).
  - Quiet footer: `Own £9.99 · Club £24.99/yr` (Free), `Join Club · £14.99 First Year` (Full Edition), or `Founding Member · Since Jan 2027` (Club, zero upsells).
- **Right Page (3 Seamless Views inside the Same Book):**
  1. **Card Packs (`Deals 1 to 200` across 10 spreads of `5×4`):** Vertical playing-card packs with zero corner ranks. Free opens Deals `1` to `3`; Deals `4` to `200` sit sealed in burgundy-and-gold De La Rue packs. States: Solved (gilded emerald + time & moves + `★`), Saved (navy ribbon + `X/104`), Unfinished (crimson ribbon + `X/104`), Open (clean ivory). Hover/press lifts cleanly (`Replay` / `Resume` / `Try Again` / `Deal`).
  2. **`The Guest Book` (8 Unified Die-Stamped Enamel Medallions):**
     1. **Caller** (`0 Deals`) · Visiting card
     2. **Tea Guest** (`3 Deals`) · Bone-china teacup
     3. **Dinner Guest** (`10 Deals`) · Silver chamberstick
     4. **Weekend Guest** (`25 Deals`) · Leather Gladstone bag
     5. **Guest of Honour** (`50 Deals`) · Gilded laurel star
     6. **Keyholder** (`100 Deals`) · Deep emerald & gold skeleton key
     7. **Confidant** (`150 Deals`) · Crimson & gold `M` seal
     8. **Heir to the House** (`200 Deals`) · Sovereign obsidian, emerald & gold crest
  3. **`Past Daily Archive` (Club):** Scrollable ledger of previous daily hands, each playable with deterministic date seeding.

---

## 4. Locked Commercial Model (Option B)

Never use the words *Pro* or *Premium* anywhere. Zero 99p coin/Assist store.

| Tier | Price | What Is Included |
|---|---|---|
| **Free** | `£0` | Practice Weave, **Deals 1 to 3**, *The Card Room*, Unlimited Undo, 3 Hints/deal, free `Check Hand`, free **Sunday Milligan** every Sunday, 1 free Rewind/Solve. |
| **Own Miss Milligan (Full Edition)** | **`£9.99` once** | Permanent ownership of all **200 proven deals**, all 5 Edwardian rooms + Night Cards, full 1890s music & ambience, 10 Rewinds/Solves, free Sunday Milligan. |
| **The Milligan Club** | **`£24.99/year`** (`£3.99/month`) | Everything in Full Edition + **The Daily Milligan** (Mon to Sat + Archive + Today's Honour Roll + Monthly Cup), permanent sequential **Member No.**, Unlimited Hints & Rewinds, seasonal rooms & records. |
| **Option B Upgrade Credit** | **`£14.99` Year 1** | Anyone who already owns the `£9.99` Full Edition gets their **`£9.99` credited in full** on their first year in The Club (`£14.99` Year 1, renewing at `£24.99/year`). Permanent ownership of the Full Edition is always kept if they later cancel Club. |

---

## 5. Built-In Growth & Retention Loops (Must Ship in Swift v1.0)

Designed so downloads do not fall off a cliff after Month 1:

1. **Spoiler-Free Share Result (`UIActivityViewController` / WhatsApp & Messages):**
   - Present on every Victory sheet (especially **The Sunday Milligan** and **The Daily Milligan**).
   - Copies/shares a crisp, spoiler-free Edwardian card:
     ```text
     Miss Milligan · Sunday 18 January
     Solved in 12:05 · 168 moves ★
     Standing: Weekend Guest
     missmilligan.com
     ```
2. **Graduation Moment at Deal 3 (`Tea Guest`):**
   - Winning Deal 3 awards the player's first real Guest Book medallion (**Tea Guest**) directly inside the Victory Sheet before showing Deals 4 to 200 waiting, turning the paywall into a milestone.
3. **Gentle Native Review Prompt (`SKStoreReviewController`):**
   - Triggered **only once** right after a joyful win (winning Deal 2, or winning Deal 3 if skipped) and **never** mid-hand, on launch, or after a resignation. Goal: sustain a **4.8+ star rating** to lock in top App Store Search rankings.
4. **Opt-In Sunday / Daily Morning Reminder (`UNUserNotificationCenter`):**
   - Off by default; clean quiet toggle inside `Menu > Game`.
   - Free & Full owners: Sunday 08:30 local time (*"The Sunday Milligan is on the table."*).
   - Club members: Daily 08:00 local time (*"Today's Milligan hand is dealt."*).
5. **Apple App Store Launch & Re-Feature Checklist:**
   - **6 to 8 weeks pre-launch:** Register for **Apple Small Business Program** (15% fee instead of 30%) and submit App Store Connect **Editorial Nomination** pitching the 1890s history, zero-ad craft, and bespoke acoustic design.
   - **ASO Keywords:** `patience card game`, `two deck solitaire`, `solitaire no ads`, `hard solitaire`, `churchill solitaire`, `miss milligan`, `victorian solitaire`.
   - **Seasonal In-App Events (Free App Store placements):** *The Christmas Deal* (late Dec), *The Monthly Cup* (1st of each month), and new seasonal Rooms/Gramophone records.
   - **Press priority:** UK broadsheets (*The Telegraph*, *The Guardian*, *The Times*, *Country Life*, *BBC Radio 4*) alongside tech press (*TechCrunch*).
   - **Web-to-App funnel:** `missmilligan.com` acts as an evergreen SEO + playable demo funnel pointing directly to the App Store.

---

## 6. Swift / iOS Technical Architecture

- **UI & Gameplay:** SwiftUI for the Open Deal Book, Guest Book, Menu Folio, Victory, and Club sheets; SpriteKit or CADisplayLink-driven UIKit layer for 120Hz ProMotion tactile card dragging, velocity tilt, and deal arcs.
- **Audio:** `AVAudioEngine` with offline-loaded studio card foley, convolution reverb room impulse, loopable ambient beds, and public-domain 1890s classical recordings.
- **Monetisation (`StoreKit 2`):**
  - Non-consumable IAP: `com.missmilligan.full_edition` (`£9.99`).
  - Auto-renewable subscriptions: `com.missmilligan.club_annual` (`£24.99/yr`) and `com.missmilligan.club_monthly` (`£3.99/mo`).
  - **Option B (`£14.99` Year 1 Credit):** StoreKit 2 **Promotional Offer** (`club_annual_owner_credit`, `£14.99` for 1 year) signed cleanly by our lightweight backend whenever the user's StoreKit transaction history contains `full_edition`.
- **Lightweight Backend (Cloudflare Workers + D1 or Supabase) + iCloud (`NSUbiquitousKeyValueStore` / CloudKit):**
  - Syncs Deal Book progress, saved boards, Guest Book standing, and Purist Stars seamlessly across iPhone and iPad.
  - Serves the canonical **Daily Milligan** seed at midnight UTC, records **Today's Honour Roll** (unassisted vs assisted classification), and issues permanent sequential **Member Numbers** (`00001`, `00002`, ...).
