# BBX: design guide

How BBX looks, taken from the code as it is now. New UI follows this guide.

> **The app reads the token files, not this file.** Colours, fonts, sizes and spacing live in
> `src/renderer/src/design/tokens.css` and `tokens.ts`. Change both together, rebuild, then update
> this guide.

---

## 1. Principles

1. **An office, not a dashboard.** The pixel floor is the heart of the app. A character at its desk is
   the status.
2. **Pixels for character, clean type for reading.** The pixel font is for names and short titles.
   Everything people read is Inter or JetBrains Mono.
3. **Calm colour.** Warm cream surfaces, thin lines, soft accents. Colour means something: an agent or
   a status.
4. **Square and flat.** No rounded cards, blur or glass in the main app.
5. **Still panels, lively floor.** Motion belongs to the floor.
6. **Two themes.** Every screen works in light and dark.

---

## 2. Colour

Always use the token, never the hex value. In CSS: `var(--cth-cream-100)`. The `cth` prefix is the
internal name of the design system.

### Surfaces and text

| Token | Light | Dark | Use |
|---|---|---|---|
| `cream-50` | `#FFFDF5` | `#17171B` | Window ground, dialogs |
| `cream-100` | `#FFF8E7` | `#1D1D22` | Panels |
| `cream-200` | `#F4E9C7` | `#26262C` | Title bars, inset areas, hover |
| `cream-300` | `#E8D9A0` | `#313139` | Disabled fill |
| `paper-100` | `#FCFAF0` | `#1A1A1F` | Terminals, inputs, toasts |
| `paper-200` | `#F0EAD2` | `#222229` | Quiet variant |
| `ink-900` | `#1A1320` | `#DEDBD6` | Main text |
| `ink-700` | `#3D2E4A` | `#B3B0AC` | Second text |
| `ink-500` | `#6B5878` | `#96919F` | Hints, disabled text |
| `ink-300` | `#A899B5` | `#787684` | Borders |
| `ink-100` | `#D9CFE0` | `#3E3D46` | Quiet dividers |

Never use pure black or pure white. Text on an accent fill uses `on-accent` (`#1A1320` in both
themes), because `ink-900` turns light in the dark theme.

### Accents

Each agent has one accent.

| Token | Light | Light fill | Dark | Dark fill |
|---|---|---|---|---|
| `coral` | `#D96A62` | `#F3D3CD` | `#E08C82` | `#3B2724` |
| `mint` | `#5CA97A` | `#D2E7DA` | `#74C096` | `#1E3227` |
| `sky` | `#4F9FAF` | `#CFE5E9` | `#6FB3C4` | `#1F3238` |
| `lemon` | `#DCAB3C` | `#F3E4BC` | `#CFAA57` | `#332C1D` |
| `lilac` | `#9482D3` | `#E0DAF2` | `#A896E3` | `#2B2740` |
| `peach` | `#D99168` | `#F3DACA` | `#DFA57F` | `#352822` |

The fill is the `-light` token. Lemon is also the app's own accent, through `--cth-accent`.

### Status

| Token | Light | Dark | Meaning |
|---|---|---|---|
| `status-idle` | `#A199AB` | `#6F6C77` | Free, also used for sleeping |
| `status-thinking` | `#4F9FAF` | `#64ACBB` | Reasoning |
| `status-working` | `#DCAB3C` | `#D8B052` | Using a tool |
| `status-waiting` | `#6D87D6` | `#8095DC` | Waiting for another agent |
| `status-blocked` | `#D96A62` | `#DF8078` | Needs you |
| `status-success` | `#5CA97A` | `#6FB88B` | Just finished |
| `status-ghost` | `#D9D3DE` | `#6C6A76` | Its session is gone |
| `status-compacting` | `#8F7CC7` | `#9D8BD2` | Shrinking its context |
| `status-looping` | `#D6903F` | `#D69A55` | Circuit breaker is on |
| `status-typing` | `#C89838` | `#CBA24A` | You have unsent text there |

A status is shown with a colour **and** a word, never colour alone.

### Brand

The mark is "BBX" in pixel letters on yellow `#F1B53D`, dark ink for the two Bs and maroon for the X.
`tools/make-logo.cjs` draws it and writes every icon size. Edit that script, run
`node tools/make-logo.cjs`, and do not edit the images by hand.

---

## 3. Type

All fonts are bundled. Nothing is fetched when the app starts.

| Role | Font | Token |
|---|---|---|
| Titles, names, short labels | Press Start 2P | `--cth-font-display` |
| Everything people read | Inter | `--cth-font-ui` |
| Terminals and code | JetBrains Mono | `--cth-font-mono` |
| Every number in the UI | JetBrains Mono | `--cth-font-figures` |

| Size token | Size / line |
|---|---|
| `display-lg`, `display-md`, `display-sm` | 16/24, 12/20, 8/12 |
| `body-lg`, `body-md`, `body-sm` | 16/24, 14/20, 13/18 |
| `mono-md`, `mono-sm` | 14/20, 13/20 |

Press Start 2P has Latin letters only, so Chinese, Japanese, Korean and Arabic use a system font.
Leave room for longer words: the app has 11 languages. Every visible word goes through the locale
files in `src/renderer/src/i18n/locales/`.

---

## 4. Space, lines and shadow

- **Spacing** steps: 0, 4, 8, 12, 16, 24, 32, 48, 64 px (`space-0` to `space-8`). Panel padding is 12.
- **Borders** are one hairline, drawn inside the edge: `box-shadow: var(--cth-panel-border)`.
  Variants: `-inset`, `-terminal`, `-dialog`.
- **Shadow** is hard and never blurred: `--cth-shadow-hard`, 3 px in light, 4 px in dark. Use it for
  things that float.
- **Window**: at least 1280 × 800. The side panel can be dragged from 320 to 1200 px.

---

## 5. Building blocks

Use these before making a new one. They are in `src/renderer/src/components/`.

| Component | Notes |
|---|---|
| `PixelPanel` | Variants `default`, `inset`, `active`, `terminal`, `dialog`. `active` adds a 3 px accent ring |
| `PixelButton` | `primary`, `secondary`, `ghost`, `destructive`. Heights 24, 32 and 40. Moves down 1 px when pressed |
| `PixelBadge` | An 8 px square dot and a lowercase word |
| `AgentCard` | 236 × 92: portrait, name, status, model, current action, 8 step context gauge |
| `Icon` | Pixel icons drawn as SVG on a 16 × 16 grid |
| `SpritePortrait` | An agent's face, from the same drawing as the floor |
| `ToastHost` | Short messages, at most 420 px wide |
| `SettingsModal` | Settings, with shared parts in `components/settings/` |

`status-blocked` reads "needs you" and `status-typing` reads as your own draft, because the words are
written from the user's side.

### Terminals

xterm.js with JetBrains Mono. Surface colours come from the tokens and the 16 terminal colours from
`design/surfaceTheme.ts`. The light set darkens yellow and white so they can be read on cream.

---

## 6. The office floor

The floor is a 2D scene drawn with Pixi.js, in `src/renderer/src/scene/office/`.

- **Map**: `assets/maps/office.tmj`, made in Tiled, 34 × 22 tiles of 16 px. Layers for floor, walls and
  furniture, a collision layer, and named spots for desks, the café and the entrance.
- **Tiles**: *Modern Interiors* by [LimeZu](https://limezu.itch.io/). Credit is required. See
  [`ATTRIBUTION.md`](./src/renderer/src/assets/ATTRIBUTION.md).
- **Characters**: drawn in code from a recipe of skin, hair, face and clothes (`portraitArt.ts`), 18 ×
  32 px on the floor. There are 15 built-in characters, and people can make their own.
- **Movement**: 48 px a second along a path that avoids furniture.
- **Speed**: at most 30 frames a second, and stopped while the floor is hidden.

| Status | On the floor |
|---|---|
| thinking, working | Sits at the desk, with a bubble that says what it is doing |
| waiting | Sits at the desk, without the working glow |
| blocked | Walks to the door and shows "!" |
| compacting, looping | Stays at the desk with its own sign |
| success | Cheers after longer work, then walks around |
| idle | Walks around, gets coffee, waters plants |
| ghost | Half transparent |

Michael stays at the desk in every status. Mail between agents flies as an envelope. The task board on
the wall shows the real tasks.

---

## 7. Motion

- Buttons and hover change at once.
- Panels do not bounce, spring or move while idle.
- Respect *reduce motion*: CSS animation is turned off in `global.css`, and any new movement must check
  for it.

---

## 8. Words

- Short, friendly and factual. "Ada needs your permission", not "Permission denied".
- Use the agent's name.
- Sentence case, and status words in lowercase.
- Say what the user can do next when something fails.

---

## 9. Checklist for new UI

- [ ] Only tokens: no new colour, font, size or spacing value.
- [ ] An existing component was used where one fits.
- [ ] Looked at in light **and** dark.
- [ ] Looked at with a longer language, such as German, and in Arabic if the layout has a direction.
- [ ] Text contrast is at least 4.5 to 1, and borders at least 3 to 1.
- [ ] Usable with the keyboard, with a visible focus.
- [ ] New art is your own or licensed, and is listed in `ATTRIBUTION.md`.
