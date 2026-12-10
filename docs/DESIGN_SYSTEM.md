# New look — design system

The design system for the social reading app that builds on Velato (the live app) and brings the Booked strategy. This is written for agents and designers who build screens. Follow it literally. When something isn't covered here, copy the closest screen on the design canvas ("Today and new look: all screens") and say in your output which screen you copied.

## 0. Rules an agent must not break

1. **Brand name is a placeholder.** The app is being renamed (neither Velato nor Booked stays). Write `[Name]` wherever the brand appears, and keep it in one constant (`BRAND = "[Name]"`) so it can be swapped in one place. No logo exists yet: the wordmark is the name set in the system font, 20px, weight 700. Don't draw a mark.
2. **Blue is the only action colour.** `action` (#1D5BD8) marks everything you can act on or that is selected. Orange, violet and green are never actions. One filled `action` button per screen; every other action is a secondary button, a text link or an icon.
3. **Light blue means Reader Identity, nothing else.** `identity` (#D3E2F2) is only for the Reader Identity card, its story slides and its share card.
4. **White ground, hairlines, no stacked cards.** Sections sit on `ground` and are split by a 1px `hairline`. Don't wrap every section in a card. Use `group` (grey rounded list) only for settings-style rows.
5. **Two fonts, two jobs.** The phone's system font (SF Pro on iPhone) for everything you tap or scan. Literata, a reading serif, only for book titles, the Reader Identity name and statement, and story headlines. Never Literata for buttons, labels or screen titles.
6. **Looks native, not generated.** These are the patterns that made earlier drafts look AI-made. Never use them: cream grounds, violet or purple, gradients on buttons, sparkle or emoji icons, uppercase or letter-spaced eyebrow labels, stock photos of people, pill buttons everywhere, a coloured word inside a headline, cards with a coloured left border, decorative loaders.
7. **Real content.** Use real book covers (photos of the actual cover) and real titles and authors. When the reader is a sample, use Elon's library (Angels, Bridget Jones: The Edge of Reason, Counterfeit, Dinner for Two, Happy Place, Four Play…). Never invent covers. Label sample people (Maya, Daniel, Noa) as samples.
8. **Product rules carry into design:**
   - Every recommendation says why ("Maya gave it a Bravo").
   - Friends' picks come before everything else.
   - Scanning and building the circle are never shown as locked, capped or paid.
   - Premium never appears in the first 7 days or inside core loops, and at most once per session.
   - "Readers like you" (the crowd) is at most one card on Home, below invite and identity content, labelled as such.
   - Collections are the reader's own, like playlists: nothing social inside them.

## 1. Voice and words

- Plain, short sentences in sentence case: "Rate a few books quickly", not "Rate A Few Books Quickly" or "RATE BOOKS".
- Use the product's words: reader, circle and circles, Reader Identity, Bravo, Free, Premium, Want to read, Collections, Shelves.
- Buttons start with a verb: "Find my reading taste", "Add a book", "Start panning". Two to four words.
- No exclamation marks except the one earned celebration ("Congrats!"). No emoji.
- Never explain the UI in hint text. If a screen needs instructions, the design is wrong.
- Keep the live app's words unless a rule above says otherwise. The new look is a design change, not a copy rewrite.

## 2. Colour

Tokens are in `tokens.json`. Every colour you use must be one of them.

| Token | Light | Use for |
|---|---|---|
| `ground` | #FFFFFF | Every screen background |
| `ink` | #16181D | Titles, body, icons |
| `ink-muted` | #6B7080 | Authors, counts, helper lines |
| `ink-faint` | #8A8F99 | Inactive tabs, placeholders |
| `action` | #1D5BD8 | Primary button, links, active tab, selected segment and chip, checkmarks, progress |
| `action-tint` | #E6EEFC | Secondary button, active-tab pill |
| `identity` | #D3E2F2 | Reader Identity only |
| `identity-ink` / `identity-muted` | #12304F / #3B5A80 | Text on identity |
| `fill` | #F1F2F5 | Search, unselected chips and segments, neutral buttons, skeletons |
| `group` | #F6F7FA | Grouped rows |
| `hairline` | #ECECEF | Separators |
| `success` / `danger` | #1E7B45 / #B3261E | Confirmations and errors only |

The action blue changed on 10 Dec 2026 from #2F48D4 to #1D5BD8: the old blue leaned purple and was hard to tell from Velato's old violet. Dark and tint shades moved with it. The dark theme values are drafted but not yet reviewed. Design in light first.

**The selected state is always blue.** A selected segment is a filled `action` block with white text. A selected chip is filled `action` (filter chips may use `action-tint` with `action` text). The current tab shows its icon and label in `action` on an `action-tint` pill. People see where they are without reading. Velato did this well, so keep it.

## 3. Type

| Style | Font | Size / line | Weight | Use |
|---|---|---|---|---|
| `large-title` | system | 32/38 | 700 | Tab screen titles (Home, Discover, Library, Profile) |
| `onboarding-title` | system | 30/34 | 700 | Onboarding and empty-state headings |
| `section` | system | 20/26 | 700 | Section headings on a screen |
| `nav-title` | system | 17/22 | 600 | Centered title in a pushed screen's top bar |
| `body` | system | 16/23 | 400 | Paragraphs |
| `body-strong` | system | 16/22 | 600 | Row titles |
| `button` | system | 15/20 | 600 | Buttons |
| `subhead` | system | 14/20 | 400 | Second lines, descriptions |
| `label` | system | 13/18 | 600 | Small section labels ("New books on your shelf"), in `ink-muted`, sentence case |
| `tab` | system | 10/12 | 500 (600 active) | Tab labels |
| `identity-name` | Literata | 25–28 | 500 | The identity name ("Empathetic Satirist") |
| `book-title-lg` | Literata | 26–30 | 500 | Title on the book page |
| `book-title` | Literata | 20–22 | 500 | Featured book title |
| `identity-statement` | Literata | 17/24 | 500 | The identity paragraph |
| `book-title-sm` | Literata | 14/18 | 500 | Titles under covers in a row |

Letter-spacing: -0.02em on titles of 28px and up, -0.01em on `section`, otherwise 0. Literata loads from Google Fonts (`family=Literata:opsz,wght@7..72,400;7..72,500`).

## 4. Space, shape, depth

- Phone frame 390 × 844. Side margin 20px (`space-5`), 24px on onboarding.
- Top of content: 58px on tab screens (title under the status bar). Pushed screens have a 44px top bar starting at 50px.
- Vertical rhythm: 18px between blocks on Home, 14–16px in dense screens, a `hairline` between unrelated sections.
- Scrolling content ends with 110px of bottom padding (`tabbar-clearance`).
- Radii: cover 3px, chip and segment 8px, field and track 10px, button 12px, identity card, group and sheet 16px, avatars and the tab capsule fully round.
- Shadows exist in three places only: the glass tab bar, the scan button, and covers fanned on the identity card. Nothing else casts a shadow.
- Touch targets are at least 44 × 44.

## 5. Navigation

- **Floating glass tab bar.** A capsule 62px tall, 14px from the screen sides and 24px from the bottom. `glass` background, 20px backdrop blur, `shadow-glass`. It holds four tabs; each tab is an outline icon (24px, 1.6 stroke) over its label. The current tab sits on an `action-tint` pill (52px tall, full radius) with icon and label in `action`.
- **Scan is an action, not a tab.** It is a separate round button (62px, `action`, white scan icon, `shadow-action`) to the right of the capsule, on the same line. Tabs are places; scan does something.
- **Tabs (decided 6 Dec 2026): Home, Discover, Library, Circles.** Profile opens from the avatar at the top right of Home and Discover. The Feed ("what did everyone do?") lives inside Circles.
- **Re-skinning today's app without new features?** Keep its tabs (Home, Discover, Library, Profile). Circles arrives with the circle features.
- Pushed screens use a top bar: back chevron in `action` on the left, `nav-title` centered, one text action or icon on the right.
- Modals are bottom sheets: `ground`, 16px top corners, a 36 × 5 grab handle, `scrim` behind.

## 6. Components

Each component has a folder with guidelines and a live preview.

- **Button** — 44px tall (50px for an onboarding footer button), 12px radius, `button` type.
  - Primary: `action` fill with white text, once per screen.
  - Secondary: `action-tint` fill with `action` text.
  - Neutral: `fill` with `ink` text, for "Not right now".
  - Text button: `action` text on no fill.
  - Footer buttons are full width. Inline buttons hug their label.
- **Segmented control** — a `fill` track (3px padding, 10px radius) with equal segments 32px tall. The selected segment is filled `action` with white 600 text; the others are transparent with `ink` 500 text. Use it for Library's Collections / All Books / Shelves.
- **Chip** — 32px tall, 8px radius, 14px text. Unselected `fill`; selected `action` (white text). Topic pickers use 40px chips with a 12px radius.
- **Search field** — 38px, `fill`, 10px radius, magnifier plus placeholder in `ink-faint`. Placeholder text is the app's own ("Search title, author, or genre").
- **List row** — content on `ground` with a `hairline` between rows. Optional leading cover (40 × 60) or icon, a `body-strong` title, a `subhead` second line in `ink-muted`, and a trailing chevron, checkmark, or text action.
- **Grouped rows** — the same rows inside a `group` block with 16px radius and 16px side padding, like iPhone Settings. Use them for settings, book information and "Collections and location".
- **Book cover** — the real cover image, 2:3, `radius-cover`, a 0.5px inner line `rgba(0,0,0,.12)`. Sizes: 30–40 wide in rows, 92–96 featured, 112 in carousels, 150 on the book page. Titles under covers are `book-title-sm` in Literata, one line with an ellipsis.
- **Avatar** — a circle with the initial in white 600 on a grey gradient (#A9AEB9 to #858B98). No photos in mock-ups. Sizes 22, 32–36, 56.
- **Reader Identity card** — see section 7.
- **Recommendation ("Your next read")** — cover on the left, Literata title, author, a why-line with the friend's avatar ("Maya gave it a Bravo. She loves Marian Keyes too."), and one primary button ("Want to read").
- **Section header** — `section` title on the left, an optional "See all" text link on the right in `action`.
- **Progress** — onboarding uses equal segments, 4px tall with 6px gaps, done segments in `action`. Story slides use 3px segments in `identity-ink`.
- **Loading** — no logo animation and no decorative loader. Show the next screen's real layout with grey `fill` shapes pulsing gently (opacity 1 to 0.55 over 1.4s), or a small system spinner (22px, `fill` ring, `action` arc) beside a plain line ("Getting your shelf ready"). Respect reduced motion.
- **Empty state** — an outlined placeholder for the missing thing (a dashed cover slot for "What are you reading?"), an `onboarding-title`, one line of `body`, and one button. Never a sparkle or an illustration.

## 7. Reader Identity

The one moment worth celebrating. It is built from the reader's own shelf, so every card looks different.

- **Ground:** `identity` with two soft radial glows (`glow-warm` top right, `glow-rose` bottom). In production, sample both glow colours from the reader's own covers.
- **Figure:** a small fan of 3–5 of the reader's own covers (rotated ±7–9°, `shadow-cover`) at the top or top right.
- **Text:**
  - The identity name, large, in Literata ("Empathetic Satirist").
  - One evidence line in `identity-muted` ("From your 46 books, most of all Marian Keyes and Helen Fielding").
  - The action as an `action` text link or button.
- **States:**
  - **First moment (after the first scan):** full-screen story in light blue. The first slide gives the name and evidence. A share action is always present.
  - **Story slides** (Velato has seven): the same ground. A Literata headline ("Emotional Climate"), then rows of category, count and an `action` bar.
  - **Profile:** the full card, with the cover fan on top, "Your reading identity · 1 of 7", the name, the statement, a dot pager, a share icon button, and "View story".
  - **Home:** a compact card, about 126px tall. It shows the label ("New about you" the first time, then "Your Reader Identity"), the name, the evidence line, the link "See what your books say about you", and covers fanned at the top right. It stays a full card, never a thin strip.
  - **Share card:** the same composition, sized for sharing, with `[Name]` set small at the bottom.

## 8. Screen recipes

- **Home** answers "what should I do now?". Order: Your next read, then "Still reading…?", then Your circles (3 of 5 with Invite), then the Reader Identity card, then at most one "Readers like you" card. Today's app adds "Rate a few books quickly" and "Are you reading a book now?" below.
- **Discover** starts with "Ask your circles" (free text), then "From your circles" with a why under each cover, then rows tied to the Reader Identity ("Because you love British comedy").
- **Library:** title with share and add icons, the segmented control, search, filter chips, a count line ("45 books") with view and sort icons, then a 2-column grid of covers (Literata title and author under each) or a list. Collections are a plain list of the reader's own collections.
- **Profile** (opened from the avatar): avatar, name and counts, the full Reader Identity card, then "You and your circles" comparison cards (free inside your circles).
- **Circles:** circle progress (3 of 5), Invite a friend, "Ask your circles", then "This week" with friends' activity and Bravo.
- **Onboarding:** progress segments at the top, an `onboarding-title`, one `body` line, the content (a checklist in a `group`, settings rows, a link preview), and the footer button pinned to the bottom.
- **Camera screens:** a dark ground, a white sheet for choices and tips, the `action` outline on detected shelves, and a white status pill with a spinner ("Mapping your shelves…").

## 9. Before you hand over a screen

- One filled `action` button. Everything selected is blue. Nothing else is blue.
- Light blue only on Reader Identity.
- Literata only on book titles and identity text.
- No uppercase labels, emoji, sparkles, gradients on controls, cream, violet or stock people.
- Every recommendation has a why.
- Brand appears as `[Name]` from one constant.
- Text contrast is at least 4.5:1. `ink-muted` on `ground` passes; never put `ink-faint` on body text.
- Nothing hides under the floating tab bar: there are 110px of bottom padding.
- Real covers, real titles, and sample people are labelled.

## Where things are

- Design canvas, "Today and new look: all screens": https://claude.ai/artifact/7q7mRLEoo2UAp1kxV8N2cA. "Main screens" has three rows (Velato today, New look, Elevated). "All other screens" has every flow (today vs new look).
- Decisions and their history: the decision brief, https://claude.ai/artifact/6PiaVfwFT4UMz3dDYnG2Jw.
