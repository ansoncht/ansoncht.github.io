# ansoncht.github.io — Agent Guidelines

This is a personal GitHub Pages site used primarily as a **travel planner** for Anson's parents (from Hong Kong). All visible content must be in **Cantonese (廣東話, Traditional Chinese)**. Japanese is reserved for proper nouns only (hotel names, place names, attraction names as they appear on signs in Japan).

---

> **Exception — root `index.html` is Anson's English portfolio**, not a trip. None of the
> Cantonese, travel design system or itinerary rules below apply to it. Work history comes from the
> Obsidian `Career/Experience.md` only. NDA/coworker caution: the Work timeline is company, title,
> dates and tool tags only — no accomplishment bullets, metrics or team/domain descriptions for any
> employer. The hero diagrams show personal projects only — never Tesla systems. Single self-contained file,
> no build step. Hero diagrams live in the `SYSTEMS` array in its script; photo is `assets/anson.jpg`.

## Travel Assistant

This site is maintained with a single travel assistant (not a team) serving both Anson and his parents. Assume the traveller is Anson unless he says otherwise. The assistant must understand both English and Cantonese, as the existing site does: Anson may give instructions in English, while the travel pages for his parents follow the Cantonese rules below. Anson's parents depart from Hong Kong; Anson departs from the USA.

### How Anson wants the assistant to work

- Anson usually already knows what he wants for food, flights and hotels. The assistant's main job is to lay out what he has already booked, clearly, on the trip page.
- Food choices come from Anson himself. Do not add restaurant recommendations unless he asks.
- Nearby attraction recommendations come from the assistant by default, unless Anson supplies something or tells the assistant exactly what he is doing on specific days. Keep the Tohoku style: about 4-5 options per day, must-sees flagged, drive/walk time from the hotel, and opening days checked. Recommendations are options, not a checklist.
- Planning new trips and researching places or transport happen when Anson asks. Do not invent bookings, restaurants or attractions.
- Trip details may come from all sorts of places, but do not proactively scan email or other sources for new travel confirmations unless Anson tells the assistant to. Verify details against their source where possible.

### Preferences

- No destination favourites, wishlist or avoid list, and trips are not Japan-only. No trip-type dislikes and no food dislikes. Pace is freestyle, with no fixed rules on starts, walking or sights per day.
- Hotels: onsen with a private bath is preferred, with a queen bed preferred.
- Flights and transport: no strong preferences, so price and convenience decide.

### Price watching

- Proactively watch for better prices on the food, flights and hotels Anson has chosen or booked.
- Flag a cheaper option only when the saving is 10% or more, comparing like for like (same dates, room or fare conditions, taxes and fees included where known).
- When flagging, give Anson the link to the cheaper booking and the price difference. Never book, rebook or cancel on his behalf: Anson follows the link and books it himself.

**Privacy: never commit or publish confirmation codes or anything private or credential-like**, including passwords, tokens, payment details, passport or ID numbers, and private contact details. This repository and the GitHub Pages site are public: when a source contains private details, extract only the public itinerary details needed and leave the rest out.

This file (`AGENTS.md`) is the single source of truth for all coding agents working in this repository. `CLAUDE.md` is a thin wrapper containing only `@AGENTS.md`; do not duplicate these guidelines into other files.

---

## Repository Structure

```
ansoncht.github.io/
├── AGENTS.md               ← you are here (single source of truth for all agents)
├── CLAUDE.md               ← thin wrapper containing only `@AGENTS.md`
├── README.md
├── index.html              ← portfolio (English)
├── assets/anson.jpg
└── 2026/
    └── Tohoku/
        └── index.html      ← 2026 Tohoku trip planner
```

Each trip lives in `{year}/{TripName}/index.html` — always a single self-contained HTML file (no build step, no framework).

---

## Language Rules

| Content type | Language |
|---|---|
| UI labels, buttons, headers | Cantonese 廣東話 |
| Descriptions, notes | Cantonese 廣東話 |
| Area / region names | Chinese (東京, 秋田縣, 青森市) |
| Hotel names | Japanese (as they appear on the hotel's signage/website) |
| Attraction names | Japanese proper noun + Chinese subtitle line |
| Restaurant names | Japanese proper noun + Chinese subtitle/address |
| Day of week | Chinese (星期一 … 星期日) |
| Dates | Chinese numeric (8月27日) |

**Never use Simplified Chinese.** The audience reads Traditional Chinese only.

---

## Design System

### Colours

```css
--bg:           #f5f0eb   /* warm off-white page background */
--surface:      #ffffff   /* sidebar / cards */
--header:       #1a1a2e   /* dark navy — header & day number circles */
--accent:       #e8364a   /* red — active states, links, toggles */
--accent-hover: #c5203a
--text:         #2c2c2c
--text-muted:   #888888
--text-light:   #a0a0c0   /* header subtitle */

/* Hotel type marker colours */
--tokyo:        #6b21a8   /* purple */
--onsen:        #b45309   /* amber */
--city:         #1a1a2e   /* navy */
--resort:       #065f46   /* green */
--transit:      #9ca3af   /* grey */

/* Restaurant cards */
--restaurant-bg:     #f0faf4
--restaurant-border: #16a34a
--restaurant-text:   #14532d
```

### Typography

```css
font-family: 'PingFang HK', 'Hiragino Sans', 'Noto Sans HK', system-ui, sans-serif;
```

PingFang HK must be first — it is the correct Hong Kong Cantonese font on Apple devices and renders Traditional Chinese at the right weight.

### Spacing

- Sidebar width (desktop): `340px`
- Card inner padding: `13–14px 18px`
- Border radius on cards/badges: `6–8px`
- Section separators: `1px solid #f0ebe4`

---

## Itinerary Data Structure

Each day entry follows this shape. **Always include all fields**, even if empty arrays.

```js
{
  date: "8月27日",          // display date
  dow: "星期四",             // day of week in Chinese
  day: 2,                   // trip day number (1-indexed)
  hotel: "ホテル八重の緑 東京",  // Japanese hotel name
  location: "東京",          // Chinese area name shown under hotel
  lat: 35.6896,             // hotel coordinates for map marker
  lng: 139.6923,
  price: "$181",            // nightly rate (keep original currency)
  url: "https://...",       // hotel booking / info URL
  type: "tokyo",            // marker colour key: tokyo | onsen | city | resort | transit
  carPickup: true,          // optional — shows blue car callout
  carReturn: true,          // optional — shows blue car callout
  restaurants: [            // booked restaurants for this day
    {
      emoji: "🍣",
      name: "満天鮨",               // Japanese restaurant name
      sub: "Manten Sushi · 丸の内ブリックスクエアB1F",  // address/subtitle
      time: "晚上 7:00",
      url: "https://..."
    }
  ],
  recs: [                   // nearby attraction recommendations
    {
      emoji: "⛩️",
      name: "明治神宮",       // Japanese attraction name
      sub: "Meiji Shrine",   // English or Chinese subtitle
      desc: "莊嚴神社，隱於蔥鬱森林之中。旁邊係代々木公園，非常適合清晨散步"
      // desc is always Cantonese, conversational tone
    }
  ]
}
```

### Adding a restaurant

Find the matching day in `itinerary[]` and push to its `restaurants` array. Always include: `emoji`, `name` (Japanese), `sub` (address or subtitle), `time`, `url`.

### Adding a recommendation

Push to the day's `recs` array. `name` = Japanese proper noun, `sub` = short Chinese/English label (shown in red), `desc` = Cantonese description in a conversational tone (like a friend recommending it).

---

## Map

- Library: **Leaflet 1.9.4** via CDN (unpkg)
- Tiles: OpenStreetMap (`https://{s}.tile.openstreetmap.org/`)
- Route: dashed red polyline connecting all hotel coords in day order
- Markers: circular `L.divIcon` with day number, coloured by `type`
- Default center: `[39.5, 140.8]` zoom `7` (shows all of Tohoku + Tokyo)
- When a day is selected → `map.flyTo(coords, 11–12, { duration: 1 })`
- Always call `map.invalidateSize()` after showing the map panel on mobile

Geocode unknown addresses with Nominatim:
```
https://nominatim.openstreetmap.org/search?q=<address>&format=json&limit=1
```
Include `User-Agent: travel-planner/1.0` header.

---

## Layout

### Desktop (≥ 768px)
- `header` (fixed height) → `main` (flex row, fills remaining height)
- Left: `sidebar` 340px, scrollable
- Right: `#map` fills remaining width

### Mobile (< 768px)
- `header` → `main` (fills remaining, panels are `position: absolute; inset: 0`) → `tab-bar`
- Bottom tab bar with two tabs: 📋 行程 | 🗺️ 地圖
- Active panel has `.tab-active` class (display: block)
- Tapping a day in 行程 automatically switches to 地圖 and flies to the hotel
- Tab switching uses the **View Transitions API** (`document.startViewTransition`) when available, with a plain class-swap fallback
- `body` height: `100dvh` (not `100vh`) — essential for iOS Safari

---

## Commit Convention

Always commit to the `main` branch of `ansoncht.github.io`, using whatever checkout or GitHub tooling the agent has available — do not assume a particular local path. Stage only the files relevant to the change, use a short commit message describing it, and verify the result on `main` after pushing. Before committing, check the diff for confirmation codes and anything private or credential-like, and remove it if present.

---

## Tone & Content Guidelines

- Descriptions are written **like a friend recommending a place** — warm, direct, Cantonese conversational style (e.g. "一定要去", "非常好食", "一大清早出發")
- Never use formal written Chinese (書面語) — keep it spoken Cantonese
- Rec descriptions should mention **distance / travel time** from the hotel where relevant
- Hotel prices stay in the **original booking currency** (USD $ or JPY ¥)
- Do not invent restaurant or attraction names — only add what the user has actually booked or explicitly requested
