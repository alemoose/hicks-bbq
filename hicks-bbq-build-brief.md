# Hicks Bar-B-Q — Website Build Brief

A complete build specification for a real client website. Read this entire
document before writing any code.

---

## 0. How to use this document

- **You are Claude Code.** This brief is the single source of truth for the build.
- **Use the frontend-design skill.** Read `/mnt/skills/public/frontend-design/SKILL.md`
  before writing any markup or styles, and follow it.
- **Build Phase 1 only, for now.** Sections 1 through 7 below. Phases 2 and 3
  (Sections 8 and 9) are specified so the architecture is informed, but do NOT
  build them unless explicitly asked.
- **Build section by section.** After each section, save the file and stop so the
  user can preview. Do NOT start a local server, do NOT run a dev/watch command,
  do NOT open the file in a browser. The user previews everything themselves.
- **This is a specific site for a specific business.** No template reuse, no
  generic restaurant layout.

---

## 1. The business

Hicks Bar-B-Q is a family-owned pit barbecue joint that has operated out of the
same cinder-block building on Highway 43 in Northport, Alabama since 1975. It is
a beloved 50-year local institution, not a trendy concept. It is a warm cinder-block window joint, and the site must respect that.

| Field | Value |
|---|---|
| Name | Hicks Bar-B-Q (also styled "Hicks Barbeque") |
| Established | 1975 |
| Address | 4400 Highway 43 N (US-43), Northport, AL 35473 |
| Phone | (205) 339-3678 |
| Facebook | facebook.com/HicksBarbecue |
| Hours | Wed–Fri 11am–7pm, Sat 11am–6pm, closed Sun–Tue *(confirm with owner before launch)* |
| Known for | Hand-chopped pork, cheeseburgers, ribs, loaded fries |
| Character | Cinder-block building, hand-painted sign, sells out daily, family-run |
| Catering | Yes. Prefers 3 days notice. Also does fundraisers and large same-day orders. |
| Useful fact | 1 lb of chopped pork makes about 6 small BBQ sandwiches |
| Note | Pork is hand-chopped daily. Sauce, slaw, and beans are all homemade. |
| Note | They actively run holiday preorders and have merch. |

**Real taglines (use their own words, do not invent new ones):**
- "Good food. Big portions. Community strong."
- "Good food. Good people. Great memories."
- "Pork hand-chopped daily."
- "Thank you for supporting local."

---

## 2. Design direction

### The philosophy

The target aesthetic is the elite-BBQ visual language: dark, cinematic,
documentary, restrained. But Hicks is a true 50-year heritage business, not a
new concept chasing that look. So the prestige here comes from presenting their
**real, earned heritage** with confidence and restraint, not from faux-luxury
polish.

**Two rules that override everything else:**

1. **Heritage is the brand.** Lean fully into 1975, the cinder-block building,
   the hand-painted sign, hand-chopping, family, half a century on Highway 43.
   Most acclaimed BBQ brands manufacture this feeling. Hicks genuinely has it.
2. **Stay warm, never cold.** Hicks sells $4.75 sandwiches and says "community
   strong." Restrained and confident, yes. Cold, minimal, or expensive-feeling,
   no. Keep human warmth: hands, people, the pit, the family.

### Design references

- **Franklin Barbecue** (franklinbbq.com) — the homepage is essentially a
  documentary photo gallery with very little copy. Emulate the photography-led
  layout and the restraint.
- **Burnt Bean Co.** (burntbeanco.com) — near-black palette with a single warm
  accent, scarcity ("'til we sell out") worn as a badge. Emulate the dark
  palette and confident tone.
- **Goldee's Barbecue** (goldeesbbq.com) — confidence through stark restraint.

### Do

- Dark charcoal / near-black palette
- Warm ember accent, used sparingly
- Large documentary-style photography as the primary design element
- Smoke, fire, shadow, texture, grain
- Restrained, characterful typography
- Storytelling and craft over advertising
- Generous negative space, minimal UI
- Strong regional identity (Northport, Highway 43, Alabama, since 1975)

### Avoid

- Bright or primary color schemes
- Generic food stock photography
- Cluttered menu promotions, banners, or "deals" everywhere
- Overexplaining; long paragraphs nobody reads
- A corporate or chain-restaurant layout
- Overcorrecting into cold, sterile, minimal luxury
- Torn-paper edges, novelty section dividers, or template gimmicks

---

## 3. Brand system

### Color palette

| Token | Hex | Use |
|---|---|---|
| `--char` | `#14110f` | Primary background, near-black warm charcoal |
| `--coal` | `#1e1916` | Section surface |
| `--smoke` | `#29221d` | Raised surface, cards |
| `--bone` | `#f1e6d2` | Primary text, warm cream |
| `--bone-dim` | `#a7977f` | Muted / secondary text |
| `--ember` | `#d7542a` | Primary accent (CTAs, glow, highlights) |
| `--brick` | `#b53024` | Heritage red, for logo and small heritage marks |
| `--gold` | `#d99f3e` | Tertiary accent, use sparingly |
| `--line` | `rgba(241,230,210,0.10)` | Hairline borders |

Vary section backgrounds subtly between `--char` and `--coal` so sections read
as distinct without breaking the dark, unified feel.

### Typography

Intent: a heritage display face with character and warmth, paired with a clean,
highly legible body. Restraint over flash.

- **Display / headlines:** a heritage serif or warm slab. Recommended: **Zilla
  Slab** or **Bitter**. Avoid poster-style condensed faces (Anton, Oswald) and
  generic geometric sans.
- **Script accent:** a brush script, used ONLY for the word "Hicks" in the
  wordmark, nowhere else. Recommended: **Yellowtail**.
- **Body / UI:** a clean, warm grotesk. Recommended: **Hanken Grotesk**.

Google Fonts via `<link>` is fine. Self-hosting for performance is optional.

### Logo

The client has two real logo assets the user will provide:
1. A hand-drawn cursive "Hicks" + boxed "BAR·B·Q" lockup with a building
   illustration.
2. A circular "HICKS BBQ — EST. 1975" flame badge.

- For the hero wordmark, echo their real construction: "Hicks" in the brush
  script above "BAR·B·Q" in a bordered slab box.
- Use the circular flame badge as a small mark in the nav and footer.
- Use the building illustration as a heritage visual in the Story section.
- Until the user supplies the files, render a clean typographic stand-in that
  matches the construction above.

### Voice and copy

Warm, plain-spoken, confident, unhurried, Southern. No hype, no marketing
adjectives, no exclamation overload. Short. Let the food and the history talk.
Use their real taglines. Example good copy: "Hand-chopped every day. Same pit,
same Highway 43, since 1975."

---

## 4. Photography (the highest-priority asset)

The single biggest factor in whether this site reads as premium is photography.
The reference sites look elite because they are 80% large, dark, documentary
photographs. This cannot be faked with CSS.

### Shot list needed

1. Hero: the pit with rolling smoke, or the cinder-block building exterior in
   warm light
2. The hand-painted "Hicks Pit Bar-B-Q — Est. 1975" building sign
3. Chopped pork, close up, on the block (the signature dish)
4. Hands chopping pork (craft and action)
5. A loaded plate or the cheeseburger (appetite)
6. Ribs / a slab
7. Pit, fire, or smoke detail
8. An employee at work, or customers at the window (human warmth)

### Style

Dark, warm, documentary. Natural or low warm light, real and slightly
imperfect. No flash, no staged stock-photo look, no bright white plates on
white tables.

### Build behavior

- Create an `/assets/` folder and reference photos from it.
- Where a real photo is not yet available, render a tasteful, clearly-labeled
  dark placeholder block so the layout is photo-ready and obviously intentional.
- Never substitute generic stock photography.
- The user will supply real photos from the client's Facebook page and a
  dedicated photo shoot.

---

## 5. Tech and build rules

- **Stack:** static HTML, CSS, and vanilla JavaScript. No framework.
- **Phase 1 structure:** a single self-contained `index.html`, plus an
  `/assets/` folder for images and any self-hosted fonts. Fast to deploy, easy
  to share as a pitch.
- **Responsive:** mobile-first. The client's customers will mostly view on
  phones. Test all breakpoints.
- **Performance:** lightweight. Optimize and lazy-load below-the-fold images.
  Target strong Lighthouse scores.
- **Accessibility:** semantic HTML, alt text on all images, sufficient color
  contrast, keyboard-navigable interactive elements.
- **Phase 1 preorder flow is a front-end simulation.** In-memory JavaScript
  state only. No backend, no real payment, no data storage. It exists to show
  the client the experience.
- **Build rule, important:** build section by section. After each, save the
  file and stop. Do NOT start a local server, run a watch/dev command, or open
  a browser. The user previews everything.

---

## 6. Site structure — Phase 1 (build this now)

A single-page site. Sections in order:

### 6.1 Navigation

Sticky, becomes a frosted dark bar on scroll. Left: logo (flame badge + "Hicks
Bar-B-Q"). Links: Since 1975, Menu, Preorder, Visit. Right: a "Start a Preorder"
button in `--ember`. Collapses to a clean mobile menu.

### 6.2 Hero

Full-viewport, dark. A large documentary photo (the pit and smoke, or the
building) is the dominant element. Wordmark: "Hicks" script over a boxed
"BAR·B·Q". A small line: "Pit Bar-B-Q · Northport, Alabama · Est. 1975". One
short tagline from their real lines. Two CTAs: "Start a Preorder" (primary,
ember) and "See the Menu" (ghost). Restrained. Let the photo carry it. Add a
subtle dark gradient behind any text over the photo so it stays legible.

### 6.3 Story — "Since 1975"

Heritage section. A real photo or the building illustration on one side,
left-aligned text on the other. Keep copy to two short paragraphs maximum: 50
years on the same slab of Highway 43, the cinder-block building, pork
hand-chopped daily, family-run, sauce and slaw and beans all homemade. One pull
line: "Good food. Good people. Great memories." Optionally three small heritage
markers (Est. 1975 / Hand-chopped daily / Homemade sauce). Photo-led, not a wall
of text.

### 6.4 Menu

The full real menu (Section 7). Restrained and typographic, true to the
client's actual black-background menu. Group by category with clean tabs or
clearly separated sections. Note "All plates include 2 sides and bread." Note
that sauce comes on the side. At most one or two food photos as section
accents, not a photo per item. No promotional clutter.

### 6.5 Preorder (Phase 1: simulated)

A strong feature section plus a simulated multi-step flow. This is the hook for
the sales pitch, so it must feel real even though it is a front-end simulation.

Section copy: holidays and game days get busy and Hicks sells out; reserve and
prepay ahead, and the order is packed and waiting, no line, no phone tag.

Simulated flow (modal or step view):
1. Choose items: pork by the pound, ribs by the slab, smoked chicken, homemade
   sides by the pint, BBQ sauce. Quantity steppers, running total.
2. Pickup details: pickup day (next open Wed–Sat), pickup time, name, phone.
3. Payment: a Stripe-styled checkout screen. Clearly label it as a demo, e.g.
   "No card is charged in this demo."
4. Confirmation: an order number, pickup day and time, total, and a visible
   "preorder slots remaining" counter that decrements (shows the cap concept).

Keep all state in memory. No backend in Phase 1.

### 6.6 Good to Know

A short FAQ. Four to six items, drawn from the client's real information: do you
sell out (yes, come early or preorder), is the pork really hand-chopped (yes,
daily; sauce/slaw/beans homemade), can I call my order in (yes; in-person gets
priority when busy; preorder is the safe bet), catering and fundraisers (yes,
3 days notice preferred; 1 lb chopped pork makes ~6 small sandwiches). Tight,
no overexplaining.

### 6.7 Visit

Address, hours, phone, Facebook link, and a map. Include the honest line: on
busy days they can sell out before close, so come early or preorder. Hours:
Wed–Fri 11am–7pm, Sat 11am–6pm, closed Sun–Tue (flag to confirm with owner).

### 6.8 Footer

Logo, the tagline "Good food. Good people. Great memories.", address, phone,
hours, Facebook, and "Thank you for supporting local." While this site is still
a sales mockup, include one small line noting it is a mockup; remove that line
for the live site.

### 6.9 Merch (optional, low priority)

The client has merch. A small mention or a single tasteful section is fine if it
fits naturally. Do not let it add clutter. A real merch shop is a Phase 2+ idea.

---

## 7. The menu (real data — use exactly)

### Sandwiches
*Two prices = Regular / Large.*

| Item | Regular | Large |
|---|---|---|
| Pork | $4.75 | $5.75 |
| Chicken | $5.60 | $6.10 |
| Hamburger | $4.25 | $5.25 |
| Cheeseburger | $4.75 | $5.75 |
| Mike B. Burger | $7.25 | — |
| Rib | $9.00 | — |
| Ham | $4.50 | — |
| Ham & Cheese | $5.50 | — |
| Steak Sandwich | $5.00 | — |
| Grilled Cheese | $3.50 | — |
| Hot Dog | $3.50 | — |
| Corn Dog | $5.25 | — |
| Chicken Finger | $3.50 | — |

### Plates
*All plates include 2 sides and bread.*

| Item | Price |
|---|---|
| Pork Plate | $12.50 |
| Chicken BBQ Plate | $13.00 |
| Chicken Finger & Fries | $10.00 |
| Chicken Finger Plate | $13.00 |
| Rib Plate | $14.00 |

### Sides & Fixins

| Item | Regular | Pint | Gallon |
|---|---|---|---|
| Potato Salad | $4.00 | $6.50 | $40.00 |
| Coleslaw | $4.00 | $6.50 | $40.00 |
| Baked Beans | $4.00 | $6.50 | $40.00 |

| Item | Price |
|---|---|
| Chicken Fingers | $5.75 |
| Onion Rings | $5.00 |
| French Fries | $4.00 |
| Chips | $1.00 |
| BBQ Sauce (2oz / 4oz / 10oz) | $0.75 / $1.50 / $4.00 |
| Extra Sauce | $0.75 |

### By the Pound

| Item | Half | Whole |
|---|---|---|
| Chopped Pork | $9.50 | $15.50 |
| Sliced Pork | $9.75 | $15.75 |
| Ribs | $9.50 | $15.50 |
| Chicken | $6.50 | $13.00 |
| Slab of Ribs | $29.00 | — |

### New

| Item | Small | Large |
|---|---|---|
| Loaded Nachos | $9.00 | $16.00 |
| Loaded Fries | $9.00 | $16.00 |
| Cheese Fries | $6.50 | $12.00 |

---

## 8. Phase 2 — Real preorder system (build only when the client signs)

Goal: turn the simulated preorder flow into a real one. Customers reserve and
pay; the order is locked and prepaid, which eliminates no-shows.

This is no longer a static site. It needs a host that supports serverless
functions (Netlify, Vercel, or Cloudflare Pages all offer this on a free tier).

### Payment

- Use **Stripe Checkout** (Stripe-hosted payment page). The site does not handle
  card data and needs no PCI payment backend.
- A small serverless function creates a Stripe Checkout Session from the
  selected line items and quantities, then the site redirects the customer to
  it. Quantities vary, so a function is preferred over fixed Payment Links.

### Slot cap

- The "maximum preorders" limit is the one piece that needs real server-side
  logic. A serverless function checks and decrements a count before allowing
  checkout, and the form closes when the limit is reached.
- Store the count somewhere simple: a serverless KV store, or a single cell in
  a Google Sheet. Keep it minimal.

### Order data flow

- On successful payment, a **Stripe webhook** fires.
- A serverless webhook handler routes order details (name, phone, items, pickup
  day and time) into a Google Sheet and/or emails the restaurant.
- A no-code connector (Zapier or Make) doing Stripe → Google Sheets is an
  acceptable simpler alternative to a custom webhook handler.

### Structure change

Introduce an `/api` (or `/functions`) folder for the serverless functions
alongside the static front end. Note for the user: this moves the project out
of "brochure site" scope and should be priced as a functional build.

---

## 9. Phase 3 — Owner dashboard (build alongside Phase 2)

How the owner sees and manages preorders.

### Default (recommended): no custom dashboard

- The **Stripe Dashboard** already shows every payment, customer name, and
  amount.
- The **Google Sheet** from Phase 2 shows items and pickup time per order.
- Together that is a complete, robust, zero-maintenance "dashboard." The owner
  logs into Stripe and opens the Sheet. Recommend this by default.

### Optional: custom in-site admin

Only if the owner specifically wants a branded in-site view:

- A password-protected `/admin` page listing preorders from the data store.
- Filter by pickup day, mark orders fulfilled.
- Requires authentication and reading the data store. More to build, more to
  maintain. Treat as an upsell, not a default.

---

## 10. Build order

1. Read the frontend-design skill.
2. Set up `index.html` and the `/assets/` folder, fonts, color tokens, base
   styles, grain/texture.
3. Nav.
4. Hero.
5. Story — "Since 1975".
6. Menu.
7. Preorder section and simulated flow.
8. Good to Know.
9. Visit.
10. Footer.
11. Responsive pass across all breakpoints.
12. Accessibility and performance pass.

After each step: save the file and stop for the user to preview. Do not start a
server or open a browser at any point.

Stop after Phase 1 (steps 1–12). Do not build Phases 2 or 3 unless asked.
