# Topbar Rules — Full Reference (Aura)

Detailed architecture and usage rules for the Topbar across Flows and Fusion applications. Read this file when you need the full rule set beyond the quick reference in `SKILL.md`.

**Import:** `@cognite/aura/components/topbar` — part of the published `@cognite/aura` npm package (install it with your package manager if missing). There is no shadcn registry install.
**API source of truth:** the installed package types (`node_modules/@cognite/aura/dist/components/ui/core/topbar/topbar.d.ts`).

---

## 1. Non-negotiables

1. Every authenticated app view must render exactly **one** Topbar, composed only from the Aura Topbar primitives exported by `@cognite/aura/components/topbar`.
2. Do **not** implement a custom top bar, duplicate header, or alternate app chrome that replaces or shadows the Topbar.
3. Do **not** render **multiple** Topbars on a single page (including embedded views or nested frames).
4. Styling and behavior must follow Aura: **token-level theming only**. No ad-hoc overrides that break Aura semantics.

---

## 2. Where Topbar is omitted

The Topbar **may** be omitted only on:

- Login / auth-only screens
- Fullscreen modal or fullscreen flows that hide global chrome by design
- Other explicit shell exceptions documented by the platform team

If unsure whether a route qualifies, **default to including the Topbar**.

---

## 3. Layout contract (three regions)

### 3.1 Left section (required)

Order (left → right), all in one **left-aligned cluster** (metadata is never centered in the bar):

1. **Application mark** — `TopbarIcon` (renders an Aura `Avatar` with the Topbar's fixed size and decorative colorway). Put the app's icon inside it. Confirm props in the package types.
2. **Breadcrumbs** — Aura Breadcrumb component. All segments are **interactive links** that navigate to their corresponding route. Do not render breadcrumbs as static/non-interactive text.
3. **Inline metadata** _(optional)_ — immediately to the right of the breadcrumb, still in the left cluster (e.g. "Updated 3 hours ago", "Read-only"). String only; no links, icons, or interactive elements. Omit entirely when unused.

Breadcrumb rules:

- Application name is always the **first** segment.
- When an object is open, clicking the app name navigates back to the app's home/root route.
- When no object is open, the app name is **not** a link (it is the current location).
- Current object name appears in the **last** segment **only** when a specific object is open; otherwise omit.

Object dropdown:

- The object name may act as the **sole** trigger for an object-level dropdown **only when an object is open**.
- **No dropdown on the app name.** If app-level settings are needed, surface them in the **content area below the Topbar** (or another approved shell pattern), not in the object dropdown.
- All dropdown actions must apply **only to the currently open object** (rename, duplicate, export, delete, etc.). Do not mix in app-level or global actions.
- Use Aura components for the trigger, menu, and items only.

### 3.2 Middle section — global navigation (optional)

- **Optional slot** for **global** navigation only: controls that apply across the app shell, not page-local toolbars.
- **Tabs** — preferred for **mutually exclusive page-level** views (routes): one tab = one primary destination.
- **Segmented control** — alternative when the user switches **modes or layouts** within the app (e.g. canvas view vs code view) rather than top-level routes.
- **Size** — always **small** to match other Topbar controls.
- **Do not** place app-specific **primary** actions or a **primary CTA** in the Topbar. Those belong in the **content region below the Topbar** unless Aura documents a dedicated exception.
- **Never use a sidebar** for primary app navigation. If additional sub-navigation is needed beyond this slot, it must live within the content area.
- If the app has no global navigation or only one view, leave this section empty entirely.

### 3.3 Right section — utility strip (component API, app visibility)

The right area is `TopbarRight`, composed by the app as **one ordered strip** (`TopbarThemeSwitcher` is built in; Share, Notifications and Atlas are `TopbarAction` buttons; the user avatar is an Aura `Avatar`). Apps choose **which controls are visible** based on capabilities and product policy; **order is fixed** when a control is shown.

Fixed order (left → right within the strip):

1. **Share** — `TopbarAction`, **`variant="ghost"`**, **`size="icon-sm"`**.
2. **Notifications** — bell `TopbarAction`, **`variant="ghost"`**, **`size="icon-sm"`**.
3. **Theme** — `TopbarThemeSwitcher` (built in; ghost icon button):
   - **Light mode** → show **sun** icon; **dark mode** → show **moon** icon.
   - On click: open an Aura **Menu** with two items, **Light mode** and **Dark mode**. Exactly **one** is selected at a time; a **checkmark** indicates the current theme. Choosing an item sets that theme (radio-like behavior, not a blind toggle).
4. **Atlas** — `TopbarAction`, **`size="sm"`**, **`variant="secondary"`**, **leading icon** + label **"Atlas"**; `onClick` opens the EOS sidebar.
5. **User** — Aura **`Avatar`** (`sizes="xsm"`).

Rules:

- Include only the controls the product needs (render or omit each one); keep the fixed order for those present.
- **Atlas** opens the EOS sidebar via `sendAgentLayoutMode` (the Topbar does not open it by itself). Default **on** when the app has AI. Wire context via `integrate-fusion-agent`; do not embed a chat UI.
- Theme and user Avatar are **typically always on** for authenticated apps; hide them only when the Aura/shell API and product policy explicitly allow.
- **Do not reorder** items; **do not** override Aura styling or behavior for these controls.
- If the package adds further Topbar primitives (e.g. a dedicated agent affordance), follow the **current** `@cognite/aura/components/topbar` API — this document lists the canonical Flows/Fusion strip above.

---

## 4. Sizing

All Topbar interactive elements use **small** size unless Aura Topbar documentation explicitly prescribes otherwise. (Avatar application mark and user Avatar use **`size="small"`** as in Aura docs.)

---

## 5. Responsive behavior

- Follow Aura Topbar default responsive behavior.
- If an app fills the center slot or right strip densely, the app must handle overflow (prioritization, fewer items, progressive disclosure). This is an **app responsibility** when content is dense.

---

## 6. Accessibility & keyboard

- Tab / focus order follows **visual** order: **left section** → **middle** (if any) → **right strip** in the order defined in §3.3.
- No extra skip link or focus management requirements beyond Aura defaults at this time.

---

## 7. Loading & long labels

- Truncation, ellipsis, tooltips, loading states: follow Aura default behavior for Topbar and related primitives. Do not invent one-off patterns.

---

## 8. Configuration model

| Concern | Who controls | Notes |
|---------|-------------|-------|
| Topbar presence & single instance | App + shell | One per page; no duplicates |
| Left: application mark | App (via Aura API) | `TopbarIcon` (fixed Aura size + colorway) |
| Left: breadcrumbs | App (via Aura API) | Interactive links; app name navigates to home only when object is open |
| Left: inline metadata | App | Optional plain string **after breadcrumb**, left cluster only; never centered; no interactive elements |
| Object dropdown | App (items), platform/Aura (presentation) | Object name only, object-scoped actions only; no app-level dropdown |
| Middle: Tabs or Segmented control | App | Optional; **small**; global routes (Tabs) or global modes (Segmented); never a sidebar; no primary CTAs here |
| Right: Share, Notifications, Theme menu, Atlas, user Avatar | App + Aura API | Fixed **order** when shown; each visibility toggled per capability/policy; theme uses sun/moon icons and menu with checkmarked selection |
| Theming | Aura tokens only | No arbitrary CSS |

**Open items (to be finalized):**

- System-level configuration matrix (tenant vs build-time vs runtime) per control.
- Telemetry/analytics for notifications, share, Atlas.
- Shell responsibility details (single mount point vs per-app composition).
- Lint rules and automated checks for Topbar compliance.
- Automated binding of app config / Fusion config to pre-fill Atlas answers.

---

## 9. Configuration interview protocol

The full interview is defined in `SKILL.md §2` (Step 2, pre-flight through closing summary). Run it before implementing or changing any Topbar wiring.

---

## 10. Composition & API guidance

- Compose the Topbar from its exported primitives (`Topbar` → `TopbarLeft` / `TopbarCenter` / `TopbarRight`). Use the props the package types document for each one.
- Only place Aura components inside each region.
- Do **not** bypass the Topbar by injecting a second header row or fake breadcrumbs outside the Topbar.
- Always read the actual component names and props from the installed `@cognite/aura` package types before writing code.

---

## 11. Do / Don't

**Do**

- Use `@cognite/aura/components/topbar` and compose it from its exported primitives.
- Keep **one** Topbar per page.
- Use `TopbarIcon` for the application mark at the far left.
- Keep inline metadata in the **left cluster**, **after** the breadcrumb — **never** centered in the bar.
- Make breadcrumb segments interactive links that navigate to their routes.
- Add the app name link to home/root only when an object is currently open.
- Put object dropdown only on the object name; scope all actions to that object only.
- Use the middle section for **Tabs** (page views) or **Segmented control** (mode views), **size small**, when global navigation is needed.
- Put **app-specific primary actions** in the **content area below the Topbar**, not in the Topbar.
- Use **small** size for Topbar controls; use **ghost** icon buttons for Share and Notifications (Theme is `TopbarThemeSwitcher`); **secondary** for Atlas.
- Implement theme with `TopbarThemeSwitcher` (**sun** in light mode, **moon** in dark mode, menu with the active **Light mode** / **Dark mode** row selected).
- Respect fixed **order** and Aura styling for the right strip.

**Don't**

- Don't build a custom top bar or duplicate global chrome.
- Don't use multiple Topbars or a second header in embedded views.
- Don't use a sidebar for navigation — ever. Use middle Tabs/Segmented control or content-area navigation instead.
- Don't put page-specific or app-primary CTAs in the Topbar — they belong below it.
- Don't add a dropdown to the app name — use patterns **below the Topbar** for app-level settings.
- Don't mix app-level and object-level actions in the object dropdown.
- Don't render breadcrumbs as static/non-interactive text.
- Don't replace `TopbarIcon` with a hand-rolled application mark unless Aura docs explicitly allow an alternative.
- Don't override right-strip appearance or behavior outside Aura options.
- Don't use non-token styling on Topbar or its children.
- Don't use `@cognite/dune-industrial-components/navigation` (deprecated — use `@cognite/aura/components/topbar`).

---

## 12. Enforcement

1. Verify the Aura `Topbar` (`@cognite/aura/components/topbar`) is the only top-level app chrome; reject any parallel header implementation.
2. Check left section: **`TopbarIcon`** → breadcrumbs (interactive links) → optional inline metadata (string only, left-aligned after breadcrumb).
3. Check breadcrumb behavior: app name links to home only when object is open; object dropdown (if any) is on the object name only and contains only object-scoped actions.
4. Check middle section: **Tabs** or **Segmented control** at **small** if present; no sidebar; no primary CTA in the bar.
5. Check app actions: primary / app-specific actions live **below** the Topbar, not in the middle or as an extra ad-hoc header row.
6. Check right strip: when present, order is Share → Notifications → Theme → Atlas → user Avatar; ghost icon `TopbarAction`s for Share, Notifications; `TopbarThemeSwitcher` for theme; Atlas **secondary** `TopbarAction` with leading icon + "Atlas" that opens the sidebar; Aura `Avatar` for user.
7. Confirm the configuration interview (`SKILL.md §2`) was completed for new Topbar work.

---

## 13. Revision history intent

Update `RULES.md` when:

- The `@cognite/aura` Topbar exports or API change.
- Platform finalizes configuration, telemetry, shell mount, or lint rules.
- New controls are added to the right strip or center slot contract changes.
- Flows/Fusion config paths or fields used for pre-flight are standardized.
