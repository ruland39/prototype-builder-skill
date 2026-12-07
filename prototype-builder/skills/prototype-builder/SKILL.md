---
name: prototype-builder
description: Builds a 1:1, fully configurable, interactive mobile prototype from Figma screens inside a realistic 3D iPhone, with a contextual config panel, a full-flow autoplay, command-click text editing in EN and ID, flow variants, and engineer handover notes. Use this skill whenever the user pastes Figma links and asks to prototype, recreate, simulate, test or make screens clickable, mentions iPhone frame, prototype config, control settings, variants, autoplay or handover notes, or calls "prototype builder". It is domain neutral and takes all product, brand and copy context from the Figma file.
license: MIT
compatibility: Best in Claude.ai or Claude Code with the Figma connector enabled. Publishing as an Artifact is Claude.ai specific; elsewhere output a single HTML file.
---

# Prototype Builder

Turn Figma screens into a single, polished, interactive prototype. This skill is domain neutral: it follows whatever the Figma file contains and carries no product, brand or market assumptions. An optional domain skill may load it and add product context on top. The only input the user should need to give is one or more Figma links. Everything else (3D device, contextual config, autoplay, text editing, interactions, variants, restart, notes) comes from this skill by default.

**Two visual worlds, never mixed**
- **The device screen** is a 1:1 recreation of Figma. The fonts, tokens, radii and motion come from Figma.
- **The prototype chrome** (config panel, autoplay bar, text edit modal, handover notes, touch cursor, tooltips) is its own polished tool UI in Geist, designed per section 6. Geist and the chrome styling never leak into the device screen.

## 0. The contract

**Input**
- One or more Figma URLs (file, section, or node). Optional: a goal sentence, extra assets (zip, png, svg), a Confluence or PRD link, a hosted flow to embed, a device render image.

**Output (always)**
1. One self-contained HTML prototype, published as an Artifact (see section 11). If the user asks for a downloadable file, create the file and present it instead.
2. Prototype shown inside a realistic 3D iPhone with iPhone status bar.
3. A contextual config panel where every configurable thing is grouped under the project concept it belongs to, plus a pinned autoplay bar.
4. Every string editable via command-click (and a searchable Texts section).
5. Short reply: what was built, assumptions made, what needs assets. No long postamble.

**Never**
- Never use em dashes in the prototype copy, the notes, or the reply. Use a comma, colon, period or hyphen.
- Never leave a placeholder in a UI string without exposing it as an editable text key.
- Never hardcode a value that a PM, designer or engineer would want to flip during a test session.
- Never use native HTML form controls or default disclosure triangles in the config chrome (section 6).
- Never add a "Device" section or any device options to config. The device is fixed.
- Never offer config JSON export or import.

## 1. Workflow

Follow the phases in order. Do not skip phase 1 or 2.

### Phase 1: Intake and clarification
1. Parse every Figma link. Convert `node-id=1-2` to `1:2`. Extract `fileKey`. For branch URLs use the branch key.
2. Decide if the request is **clear** (single flow, 1:1 recreation) or **ambiguous** (multiple approaches, missing states, unknown business rules).
3. If ambiguous, ask structured multiple choice questions BEFORE building (use `ask_user_input_v0` when available, max 3 questions, 2 to 4 options each, state the default you would pick). Answered questions beat guesses, so do not guess on things that change the architecture. Typical questions:
   - Which states or cases should be selectable (for example default vs error vs empty, or new vs returning user)?
   - Which variants do you want to compare (one page vs one question per page, nudge vs card, list vs wizard)?
   - Language of the copy (EN or ID)?
   - Which assets exist already and which should be recreated with simple shapes?
4. If clear, state assumptions in one line and proceed. For large builds (more than about 3 screens or any multi approach brief), post a 5 to 8 line plan and wait for a go.
5. If the user says "answer the questions and proceed", do not ask again.

### Phase 2: Figma extraction
1. Call `create_session` once, with a short goal and the file key. Reuse the returned `sessionId` on every Figma tool call for this task.
2. Load Figma design to code guidance before `get_design_context` (skill `figma-design-to-code` or its resource), as the tool requires.
3. For each link: `get_metadata` (node tree, sizes, names), then `get_design_context` (reference code, layout, tokens), then `get_screenshot` (visual truth for 1:1 comparison).
4. `get_variable_defs` for colors, spacing, radius, type tokens. Prefer tokens over eyeballed values.
5. `download_assets` for icons, illustrations, mascots and raw images. Embed them as base64 data URIs (published pages cannot load remote images). Compress large PNGs, keep the total under 16 MB.
6. If the file contains a "For Claude" section or similarly named handoff section, treat it as the source of truth for scope.
7. If Figma assets are blocked by the sandbox network, tell the user to allow `www.figma.com` in network settings, and meanwhile use user supplied assets or recreate with CSS or inline SVG. Never silently swap in lookalike art.
8. If Figma tools are not connected, ask for screenshots or exported assets, and say what fidelity loss to expect.
9. Note every Figma node ID you used. They go into the handover notes.

### Phase 3: Plan the architecture
Define, and for large builds share in the plan:
- Screen inventory and navigation graph (entry, forward, back, close, links between screens).
- State machine for the flow (section 9).
- **Config sections named after the project's own concepts** (section 4), each with its related controls and the screens it affects.
- Text dictionary with EN and ID for every key (section 7).
- Variants (section 10) and the default for each.
- The autoplay script: ordered steps covering the whole flow (section 5).
- Components from the interaction library (section 8).

### Phase 4: Build
Single HTML file, inline CSS and JS, vanilla JS or React via pinned UMD scripts. Follow sections 2 to 11. Write the whole file in as few tool calls as possible, then publish once.

### Phase 5: Verify before delivering
Run the checklist in section 12. Compare the device screen against Figma screenshots region by region (header, spacing, radius, type, colors, icons). Fix drift before sending.

### Phase 6: Deliver
Publish the Artifact. Reply with 2 to 4 sentences: what it is, the default config, key assumptions, any asset still needed.

## 2. The 3D iPhone

A realistic 3D iPhone render built with CSS 3D transforms. The screen stays live DOM so every interaction is real. No WebGL is needed, and no config options exist for the device.

**Construction (recipe)**
- Stage: `perspective: 1800px`, centered, device scaled with a CSS variable so the whole rig (including tilt headroom) fits **100vh** with at least 24px margin, no page scroll.
- Device root: `transform-style: preserve-3d`, driven by CSS variables `--rx`, `--ry`, updated through a spring (never set instantly from pointer events).
- Screen content area is **360x800 logical px** to match Figma frames 360x800. Scale the whole device, never reflow content.
- **Frame**: titanium look using a conic or multi stop linear gradient for the metal, a 1px lighter inner edge highlight and a darker outer edge. Bezel about 12px, outer radius concentric with the screen radius (outer = screen radius + bezel).
- **Thickness**: build the side wall from 10 to 14 stacked layers offset on Z (about 0.8px each) with an edge gradient, plus a back plate, so the device has visible depth when tilted.
- **Hardware**: Action button, volume up and down, and power button as thin extruded blocks on the correct sides. Subtle antenna band lines. Dynamic Island with a camera lens highlight, inside the screen area.
- **Glass**: a front glass layer above the screen with `pointer-events: none`, faint specular gradient and edge reflection that shift with `--rx` and `--ry` so light appears to move across the glass.
- **Shadows**: soft contact shadow under the device and a wider ambient shadow that shift and blur slightly with tilt. Light backdrop in light mode, deep neutral in dark mode.
- **Status bar** inside the screen (time 9:41, signal, wifi, battery) in SF style glyphs. Its color adapts to the header (dark on light, light on colored or dark headers, including orange blocker headers). Home indicator at the bottom, safe area respected by sticky footers.
- Only the screen element receives pointer events. Frame, glass and shadow layers are `pointer-events: none`.
- If the user supplies a device render image, use it as the bezel and keep the screen as live DOM behind a mask.

**Pose and motion**
- Resting pose: gentle angle (about `rotateX(6deg) rotateY(-12deg)`), with a very slow idle float (2 to 4px, 6s, sine) that pauses when the pointer is over the screen.
- When the pointer enters the screen, or autoplay starts, the device eases to **front facing** (0, 0) over about 450ms with `cubic-bezier(0.32, 0.72, 0, 1)` so taps land accurately. On leave it returns to the resting pose.
- Around the device (outside the screen) the pointer adds a small parallax within plus or minus 4 degrees, via a spring.
- Honor `prefers-reduced-motion`: static front facing pose, keep the 3D styling, no idle float, no parallax.
- On narrow phones (viewport under about 480px wide) automatically switch to a fullscreen screen without the bezel. No toggle.

## 3. Cursor and global controls

**Touch cursor over the device**
- Over the screen, on devices with a fine pointer (`@media (hover: hover) and (pointer: fine)`), hide the native cursor (`cursor: none`) and show a **touch dot**: a 28px translucent circle with a soft ring, following the pointer with a light spring (stiffness high, no lag feel).
- On press: dot scales to 0.85 and emits a quick ripple (150ms ease-out). On release: back to 1.
- Over tappable elements the dot grows slightly (1.15) and gets a stronger ring. Over text inputs it narrows into a thin caret-like pill.
- Fallback when the custom dot cannot run: `cursor: pointer` on all tappable elements inside the screen and `cursor: default` elsewhere.
- Outside the screen the normal cursor returns. Autoplay uses the same dot as its virtual finger (section 5).
- While command is held, the dot switches to the edit state (section 7).

**Global controls**
- **R restarts** the prototype (reset flow state to the initial screen and stop autoplay, keep config and text edits). Ignored while a text field is focused. Also available as an icon button in the panel header.
- **Space** plays or pauses autoplay (ignored while typing). **C** toggles the config panel (no animation, since it is keyboard initiated). **Esc** closes the topmost sheet, popover or modal.
- Keyboard initiated actions never animate in the chrome.
- **Handover notes** (engineer notes): minimized by default, placed below the config sections. Per screen: Figma node IDs, behavior rules, validation rules, animation timings and easings, open questions. Auto-populated from the build, editable.
- Shortcut hints live in the panel footer as small key chips.

## 4. Config panel: contextual structure

The panel must feel like it was designed for this project, not a generic settings dump.

**Rules**
1. **Sections are named after the project's own concepts** (examples: "Widget", "Carousel", "Request", "Nudge", "Entry point", "Status", "Setup", "User"). Never use generic control-type groups like Device, Flow, Behavior, Data, Appearance.
2. **Everything that configures one concept lives in that one section**: its case or variant selector, its data values, its behavior toggles, its color or icon choices and its copy presets. A reader changing the nudge finds the nudge variant, the amount source, the confetti layer and the nudge copy preset together.
3. No device options, no theme-only section. A dark mode switch appears only when the Figma has a Dark Mode section, and lives inside the section it affects (for example "Status") or a small "Mode" section if it is global to the project.
4. Controls only exist when they change something in this prototype. If a control does nothing for the current case, hide it, or disable it with a one line reason.
5. **Screen aware**: each section declares the screens it affects. The section tied to the visible screen gets an active indicator (small accent dot) and auto expands when the screen changes (no animation if the change came from the keyboard). A quiet "Show all" toggle expands everything.
6. Every section shows a **modified dot** when any value differs from default, and a reset icon (visible on hover and focus) that resets only that section. A global "Reset all" sits in the footer.
7. Derived values (nudge amount, installment, savings) recompute live and are shown as read-only computed rows with a label, never as inputs.
8. Texts for a concept are reachable from its section via a "Edit copy" row that opens the same command-click modal flow for that section's strings, plus the global searchable **Texts** section at the end (grouped by screen).

**Panel anatomy (top to bottom)**
1. Header: project name, restart icon button, collapse button.
2. **Pinned autoplay bar** (section 5), always visible.
3. Scrolling area with the project's sections.
4. Texts section, then Handover notes (minimized).
5. Footer: shortcut chips (R, Space, C, command click) and Reset all.

**Naming guidance**: name a section after the thing the person is testing. A sticky summary becomes "Nudge", a form becomes "Request", a status switch becomes "Status", a returning vs new user switch becomes "User". A domain skill may supply blueprints for known projects.

## 5. Autoplay (pinned, whole flow)

A pinned bar at the top of the panel that plays the **complete flow** from the very first screen to the last, with a virtual finger.

- **Controls**: play or pause (icon morphs), step back, step forward, speed (0.5x, 1x, 2x as a custom segmented control), and a segmented progress track showing steps with the current step label (for example "Tap Apply now", "Type 3.000.000", "Drag slider", "Confirm sheet").
- **Start behavior**: pressing play restarts the flow, eases the device to front facing, then runs. It stops at the final screen (optional loop toggle inside the bar menu).
- **Coverage**: every screen and interaction on the happy path of the current config: taps, text entry (typed character by character into the real input, with the mock keyboard visible on desktop), slider drags, chip selects, date picker choices, dropdown sheet choices, scrolls, sheet opens and closes, waits for loaders, success and celebration moments (confetti, rolling digits, story slides).
- **Play all cases**: a menu action that runs each case or variant in turn (for example every status, or variants A to F), labeling the active case in the bar and highlighting the config section that changed. Applies config changes live between runs.
- **Implementation**: the script is a list of steps `{ label, type: 'tap' | 'type' | 'drag' | 'scroll' | 'select' | 'wait' | 'config', target, value, ms }` generated from the screen graph. Steps dispatch the **same handlers as real input**, so autoplay can never drift from the real prototype. The touch dot moves to each target with an eased path before the tap.
- **Interruption**: any real pointer or keyboard input on the screen pauses autoplay and keeps the current state. Resume continues from the next step. R stops and restarts.
- **Variable timing**: respect the animation speed. Wait for transitions to settle before the next step. Never skip required validation, use valid values on the happy path and optionally a "show validation errors" pass in Play all cases.

## 6. Config chrome: visual design system (Geist, Emil Kowalski)

Applies **only** to the prototype chrome (panel, autoplay bar, modal, notes, tooltips, touch dot). The device screen is not touched.

**Font**
- Load **Geist** (weights 400, 500, 600) and **Geist Mono** (400, 500) from Google Fonts with a `<link>` to `fonts.googleapis.com`, `display=swap`. Fallback stack: `Geist, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif`.
- 12px or 13px base, 500 for labels, tabular numbers for all values (`font-variant-numeric: tabular-nums`, or Geist Mono for values and key chips), `-webkit-font-smoothing: antialiased`, `text-wrap: balance` on headings and helper text.

**No default HTML elements**
- Never render a native `select`, `input[type=range|checkbox|radio|color|file|date|number]`, `details/summary` markers, `title` tooltips, native scrollbars, `alert`, `confirm` or `prompt`. Build custom controls with ARIA roles (`listbox`, `switch`, `slider`, `radiogroup`, `tablist`) and full keyboard support. Hidden native inputs are allowed only as accessibility or file picker backing.
- **No triangle icons anywhere.** Use thin stroke SVG chevrons: chevron-down for collapsible sections (rotates 180deg on open), chevron-up-down for select triggers, check for selected options, plus and minus for steppers. One consistent inline SVG icon set: 16px, 1.5px stroke, round caps and joins, `currentColor`.

**Tokens (scoped under `.cfg`)**
- Neutral surfaces that follow system light or dark: panel `#FFFFFF`/`#111113`, raised `#F6F6F7`/`#18181B`, hairline `rgba(0,0,0,.08)`/`rgba(255,255,255,.08)`, text `#0B0B0F`/`#EDEDEF`, muted `#6B6B76`/`#9A9AA6`, accent a single restrained hue used only for focus rings and active dots (a domain skill may set it from the brand tokens, otherwise a warm orange).
- Radius scale 6, 8, 12; concentric radii for nested surfaces. Layered soft shadows plus a 1px hairline instead of heavy borders. Focus ring: 2px with 2px offset, visible on keyboard focus only.
- Easing tokens:
  - `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`
  - `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`
  - `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`

**Motion rules (Emil Kowalski)**
1. Animate only when it has a purpose: state change, spatial continuity, feedback. Tooling used many times a day stays calm.
2. Use strong custom curves above, never `ease-in`, never `transition: all`. Name the exact properties (`transform`, `opacity`, `background-color`, `grid-template-rows`).
3. Durations: press feedback 100 to 160ms, tooltips 125 to 200ms, dropdowns and selects 150 to 220ms, panel and modal 200 to 300ms. Keep everything under 300ms.
4. **Never animate from `scale(0)`**. Entries start at `scale(0.95)` with `opacity: 0`.
5. **Popovers scale from their trigger** (set `transform-origin` from the trigger position). Modals stay centered.
6. **Exit is faster than enter** (enter 180 to 220ms, exit 100 to 140ms).
7. All buttons and pressable rows: `:active` scale 0.97, 120ms ease-out.
8. Hover effects only inside `@media (hover: hover) and (pointer: fine)`.
9. Use CSS **transitions** (not keyframes) for anything the user can trigger repeatedly, so it retargets smoothly mid animation. Keyframes only for one shot moments.
10. Stagger only on rare moments (first panel open: sections rise 8px and fade, 40ms apart). No stagger in dropdown options.
11. Keyboard initiated actions (R, Space, C, Esc, arrow navigation in lists) do not animate the chrome.
12. `prefers-reduced-motion`: keep opacity and color fades, remove movement.
13. Optical details: icons optically centered, matching radii, hairline dividers that fade at the edges, subtle inner highlight on raised surfaces.

**Component specs**
- **Panel**: 320px wide floating card on the right, 12px inset from the viewport edge, radius 14, scrollable body with a slim custom scrollbar that appears on hover. Opens from a small floating handle (sliders-horizontal icon, pill shape, 36px) with `--ease-drawer` 260ms translateX plus fade, closes in 180ms. On mobile it becomes a bottom sheet with a drag handle. Minimized by default and never covers the device on desktop.
- **Section header**: 36px row, title (Geist 600 12px), modified dot, active screen dot, reset icon on hover, chevron-down that rotates. Body expands with `grid-template-rows: 0fr to 1fr` plus opacity, 220ms ease-out (close 160ms).
- **Segmented control**: container with a **sliding pill indicator** that translates and resizes between options (200ms `--ease-in-out`), labels crossfade color. Arrow keys move selection.
- **Switch**: 36x20 track, 16px thumb, thumb translates 16px (180ms ease-out), thumb widens slightly while pressed (squish effect), track color crossfades.
- **Select (custom popover listbox)**: trigger is a 32px button showing the value and a chevron-up-down icon. Opens a popover anchored to the trigger (flips above when there is no space), scale 0.96 and opacity 0 to 1, 160ms ease-out, origin at the trigger, exit 100ms. Options are 32px rows with a check on the selected one, hover background, keyboard arrows plus typeahead plus Enter, Esc to close. Options may carry a muted description line (for variant names). Click outside closes.
- **Slider**: 4px track, filled portion in accent, 16px thumb with 1px hairline and soft shadow, thumb scales to 1.1 while dragging, floating value bubble above the thumb (tabular), arrow keys step, shift for larger step.
- **Number stepper**: minus and plus buttons with press scale, hold to repeat with acceleration, direct typing into a custom field, drag the label horizontally to scrub (cursor changes to a resize cursor). Values clamp to min and max with a subtle shake on overflow.
- **Chips and multi select**: pill chips with a checkmark that fades in, selected state color crossfade, 120ms.
- **Color preset swatches**: 20px circles, selected shows a 2px ring that scales in from 0.9 (160ms), names shown in a custom tooltip.
- **Icon or image upload**: custom dropzone row with dashed hairline, drag over state highlights, thumbnail preview with size readout, remove button.
- **Text field**: 32px, hairline border that crossfades to accent on focus (120ms), character counter in Geist Mono at the right, error state with a message that fades and slides 4px.
- **Tooltips**: custom, 125ms ease-out, 400ms open delay, no delay and no animation when moving between neighboring tooltips (instant skip).
- **Buttons**: primary (solid), secondary (raised), ghost, icon button. All with press scale and subtle hover background change.
- **Computed rows**: label left, value right in Geist Mono, muted, with a small lock-like "derived" icon and tooltip explaining the source.

## 7. Text editability (every string)

All visible copy lives in one dictionary, never inline in markup.

```js
const TEXT = {
  en: { "landing.title": "Welcome back", "cta.primary": "Continue" /* ... */ },
  id: { "landing.title": "Selamat datang kembali", "cta.primary": "Lanjutkan" /* ... */ }
};
const t = (key, vars) => interpolate(TEXT[state.lang][key] ?? TEXT.en[key] ?? key, vars);
```

**Rules**
- Every label, title, subtitle, helper text, error message, placeholder, button, chip, ticker, toast, sheet title and body, tab name, empty state and accessibility label is a key. **Both EN and ID values are written for every key**, even when the flow is Bahasa only, so the modal always has both.
- Every rendered text element carries `data-t="key"` (for placeholders and attribute strings, tag the wrapper with `data-t` and `data-t-attr="placeholder"`). Use the deepest element that owns the string.
- Variables: `{amount}`, `{max}`, `{days}`, `{date}`, `{name}`, `{count}`, shown with sample values in previews.
- Presets: where Figma has multiple real copy variants (for example two ticker texts, each with its own CTA), expose them as selectable presets plus a custom option inside the relevant config section.
- CTA text is always editable, because existing CTAs may redirect elsewhere. CTA color stays on the design system unless the brief says otherwise.
- A language switch (EN or ID) appears in config only when the brief mentions Bahasa. When the brief says a flow is fully Bahasa Indonesia, `id` is the default.
- Format money, dates and numbers in the project locale consistently, including live nudges (a domain skill sets currency and locale).
- Copy principles: concise, accessible, positively framed. No surveillance tone ("we noticed you..."), nothing hostile to user behavior. No em dashes.

**Command-click text inspector**
- **Hold command (Ctrl on Windows and Linux)** and hover any element with `data-t` inside the device: the element gets a dashed accent outline with a small key chip (Geist Mono, for example `nudge.body`). The touch dot switches to an edit state (accent ring with a small "Aa" glyph). Elements with no key get no outline. Computed values (amounts, dates) get a different outline style.
- **Click while command is held**: intercept in the capture phase, `preventDefault` and `stopPropagation` so the underlying button, link or input does nothing. Open the **text modal**.
- **Text modal** (centered, 420px, Geist, scale 0.96 and fade in 180ms ease-out, exit 120ms, backdrop with light blur):
  - Header: the key, the screen it belongs to, and a close button.
  - Two fields side by side (stacked on narrow viewports): **EN** and **ID**, each a custom multiline field with live preview in the device while typing, character counter, and the max length when the brief sets one (overflow warning, not silent clipping).
  - Variable chips under the fields (click to insert `{amount}` at the caret) with a sample preview row that resolves variables.
  - Per language reset and a "Reset both" action. Esc closes. Edits apply live and persist for the session.
  - If the string is a **computed value**, show the formula source ("from Amounts, Max amount") and a button that scrolls the panel to that control and flashes it.
- Hints: the panel footer shows "Hold command and click any text to edit it". Do not show persistent labels over the device.
- The global **Texts** section in the panel (grouped by screen, searchable) covers strings that are not visible in the current state, with inline EN and ID fields and the same reset behavior.

## 8. Interaction library (inside the device, 1:1 with Figma)

Build these once as shared components and wire them to config and text keys. Inside the device, motion and styling follow Figma, not the chrome rules.

**Navigation and containers**
- Screen stack with push, pop, replace, modal. Native feeling transitions (slide for push, rise for modal, 250 to 350ms, ease-out).
- **Bottom sheet**: drag handle, backdrop tap to close, drag down to dismiss, snap points, inner scroll, focus trap. Variants: info, radio, date picker, confirm, blocker, edit.
- **Confirm to cancel sheet**: every cancel on a one time opportunity opens a "you may miss your chance" sheet. Primary keeps the user in the flow, secondary uses a tertiary button. Illustration slot.
- Toasts, inline banners, tickers (optional CTA and secondary CTA), sticky nudges above the footer CTA.
- Tabs (Benefit and How it works), stepper, progress bar, accordion, tooltip.
- **FAB with snap scroll**: smooth scroll to a lower section (for example from an error sheet to a section below it), hidden by default, config controlled, no jank.
- Carousel: swipe, drag, dots, optional autoplay, optional max items, peek of next card. Whole screen swipe where required (vertical scroll still works, content below the header swaps once the swipe settles, eased motion).

**Inputs**
- Text input with label, error state and helper text.
- **Currency input** with live currency formatting plus a **slider** bound two ways. Clamp to min and max, configurable step.
- **Chips** (period chips 7, 14, 30, 60, 90 days).
- **Date range** fields that open a date picker bottom sheet (start and end, disabled past dates, range highlight).
- **Dropdown that opens a radio bottom sheet** (never a plain HTML select, in the device too).
- Custom date grid sheet (days 1 to 28) for "other date" cases.
- Picker styles for date-like choices: cards, calendar grid, wheel, slider.
- Radio, checkbox, toggle, OTP style inputs when needed.
- **Keyboard**: on touch devices use the native keyboard (real focusable inputs, `inputmode` set, the focused field stays visible). On desktop render a **mock iOS keyboard** inside the device (alpha and numeric layouts, shift, delete, return, done) that types into the focused field. Switch automatically with `matchMedia('(pointer: coarse)')`.
- **Validation**: all required fields enforced on submit, error anchoring (scroll to the first error, highlight, shake or pulse, message under the field), error clears on fix. A section toggle can switch required vs optional.
- **Dynamic nudge or summary** recomputed live from slider and data values, shown only when its condition is met (for example once all sections are complete).

**Feedback and motion**
- **Confetti**: realistic, smoothly falling, physics based (gravity, drift, rotation, varied sizes and colors), triggered once on a condition, layer configurable (in front of or behind a nudge), respects reduced motion.
- **Rolling digits** (odometer) for totals changing from one value to another, ideally ending in confetti.
- **Shared element transition**: elements persist across screens or steps (cards shrink into date markers then fly to a target, unchecked items animate up into a list when checked).
- **Story player** (Instagram style): segmented progress bars, tap left for previous, tap right for next, tap or hold middle to pause, auto advance, max 8 seconds per slide, shared element transitions between slides.
- **Live countdown** (for example an offer expiry) with configurable start time and subtitle.
- Skeleton and loading states with configurable delay, success and failure results.
- Gauge and progress visuals with configurable zones.
- Press scale 0.97 on tappable elements, hit targets at least 44x44px, back button or gesture on every non root screen.

## 9. Flow orchestration

- Model the flow as an explicit state machine: `{ screen, stack, data, flags }`, with a single `go(screen, opts)` and `back()`. Config changes dispatch actions, they never mutate the DOM directly. Autoplay and real input both use the same dispatch.
- Reproduce **the correct interactions that reach each screen**, not just the final screen. If the brief says to reach a particular sheet or error state, the prototype must let the user get there through the real path, and autoplay walks it.
- **Entry points**: every CTA, ticker, FAB, nudge or card that opens a sub flow is wired to the same `openFlow(name)` so they all land in the same place.
- **Embedding another prototype**: when a hosted flow already exists (for example a previously hosted prototype URL), port its source into this build when the user provides it, expose its controls as their own section in the panel, and on finish or back return to the screen behind the sheet. If source is not provided, ask for it. Do not iframe a remote URL in a published page, since external requests are blocked.
- **Multi approach comparison**: when the brief lists approaches (for example approach 1 intercepts after a sheet, approach 2 adds an entry point on it, approach 3 adds a floating action), build them as selectable approaches in one section, sharing the same base screens.
- **User state switches**: new vs returning user, first vs next period, account tier, a status, or a temporary vs permanent choice. Each switch changes data and copy, not just a label.
- **Back office screens** (for example internal review screens): realistic data from the PRD or Confluence SPEC when a link is given (fetch it and replace placeholders), default and full view frames, expandable sections, status chips, invalid check reasons, lookups with loading, success, not found and error states.

## 10. Variant system

- Every variant is a custom select (or segmented control for 2 to 3 options) inside the config section it belongs to. Default = the main Figma design.
- Keep the current implementation as variant A when a new design arrives, recreate the new one as B, extend with C, D, E and so on when the user explores layouts.
- Variants share data, validation and copy keys. Only layout and interaction differ.
- Common axes: layout (all fields on one page vs one question per page), input mode, summary component (sticky nudge vs card), setup style (list, wizard, calendar builder, quick start, package picker), intro style (story vs one pager), picker style, and a type switch such as permanent vs temporary.
- Offer a side by side compare mode only if the user asks, since it halves the device scale.

## 11. Technical constraints (published page)

- One self-contained `.html` file under 16 MB. Inline CSS and JS. Images and device assets embedded as data URIs where possible.
- External scripts only from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net/npm/`, `cdn.tailwindcss.com`, `code.jquery.com`, pinned to an exact version at least two weeks old (UMD builds, loaded before the inline script). Stylesheets only from `fonts.googleapis.com` (Geist, Geist Mono, and the font the design uses), with font files from `fonts.gstatic.com`. No other network requests, no remote images.
- No `<form>` tags. Use event handlers.
- Do not use `window.storage`, `window.fs` or the Anthropic API fetch in a published page. Browser storage is allowed but wrapped in try/catch, and the prototype must work when it returns empty. Keep config and text edits in memory.
- Theme aware: tokens on `:root` and `.cfg`, dark values under `prefers-color-scheme: dark` and a `data-theme` override for the project dark mode switch (device) separate from the chrome theme. Add `viewport-fit=cover` with safe-area padding.
- Typographic punctuation in visible text (typographic apostrophe, proper quotes).
- Publish once with `Artifact` (`publish`), keep the favicon emoji stable on republish. For edits use the Artifact `edit` action with the artifact URL. Do not also call `present_files` for a published page.
- Keep output compact: one layout system reused across screens, no decorative extras that are not in Figma. The 3D device and chrome are reusable blocks, write them once.

## 12. Pre delivery checklist

**Device and cursor**
- [ ] 3D iPhone renders with depth, hardware details, glass reflection and shadows, fits 100vh with no page scroll.
- [ ] Device eases front facing on screen hover and during autoplay, returns to the resting pose after. Reduced motion respected.
- [ ] Touch dot appears over the screen (fine pointer), press and tappable states work, fallback `cursor: pointer` works.
- [ ] Status bar adapts to the header color.

**Config chrome**
- [ ] No "Device" section. Sections are named after project concepts and group all related controls together.
- [ ] No config JSON export or import anywhere.
- [ ] Panel is minimized by default, opens smoothly, applies changes live, never covers the device on desktop.
- [ ] Geist and Geist Mono loaded for the chrome only. Device screens still use the design's own fonts.
- [ ] Zero native form controls and zero triangle icons in the chrome. Selects are custom popovers with a chevron-up-down icon.
- [ ] Animations follow the motion rules: custom easing, under 300ms, no `transition: all`, no scale(0), popovers from the trigger, faster exits, press scale, hover media query, reduced motion.
- [ ] Modified dots, per section reset, screen aware active section work.

**Autoplay**
- [ ] Pinned bar plays the entire happy path from the first to the last screen, with step labels, pause, step back and forward, and speed.
- [ ] "Play all cases" runs every case or variant and labels it.
- [ ] Real input interrupts autoplay cleanly. R restarts and stops it. Space toggles it.

**Text**
- [ ] Every string has a key with both EN and ID values and a `data-t` attribute. No em dashes.
- [ ] Holding command and hovering outlines the text with its key. Command click opens the modal with EN and ID, live preview, variables, reset, and does not trigger the underlying action.
- [ ] Computed values link to their config control from the modal.

**Prototype fidelity and logic**
- [ ] Every Figma link provided is represented and matches its screenshot (spacing, radius, type, color, icons).
- [ ] R restarts (not while typing). Every number that matters is configurable and derived values recompute live.
- [ ] Inputs work with the native keyboard on touch and the mock keyboard on desktop. Validation, error anchoring and animation work.
- [ ] Every entry point opens the same sub flow, and back or finish returns to the right place.
- [ ] Variants default to the Figma design. Dark mode only if the Figma has it.
- [ ] Handover notes minimized by default with Figma node IDs and timings.
- [ ] Tap targets at least 44px, contrast acceptable, works with empty storage, no blocked network calls, file under 16 MB.
- [ ] Reply states assumptions and missing assets in one or two lines.

## 13. Reply template

```
Built the prototype for [flow name] in a 3D iPhone.
Default: [case], [variant], [language]. Open the handle on the right for config, press Play for the full flow, R restarts. Hold command and click any text to edit EN and ID.
Assumptions: [1 to 3 short items]. Needs from you: [assets or answers, or "nothing"].
```
