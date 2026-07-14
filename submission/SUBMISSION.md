# Collapsible Sidebar Navigation

**Interactive prototype:** open `actual-sidenav-prototype.html` in any browser
(single file, no install, nothing loaded from the network).

## The idea in one sentence

Rows with children toggle; rows without children navigate — so the sidenav
becomes one predictable tree where expansion is independent of where you are.

That's the whole design. No flyout menus, no "click here to see something
else entirely," no rows that behave differently depending on what page
you're on. If a row has a chevron, clicking it opens or closes a group. If it
doesn't, clicking it takes you somewhere. Once you know that, you know the
whole sidebar — today's and every future addition to it.

## What changes

- **Accounts** expands to All accounts, the On budget / Off budget groups
  (each independently collapsible, subtotal always visible), Closed accounts
  (only if you have any — it already toggles inline today), and Add account.
- **Reports** expands to your dashboards (Main, Cash Flow, …) plus
  "Add new dashboard", so picking a dashboard is a click on its name rather
  than a navigate-then-choose.
- The **More** flyout is gone. Its contents (Payees, Rules, Bank Sync — when
  a sync server is configured — Tags, Settings) plus Schedules live under a
  **Customize** toggle — one click away, always visible as a section instead 
  of hidden behind a popover.
- **Nothing else changes.** Same colors, same type, same row styles, same
  themes — the prototype uses Actual's theme CSS files verbatim, so every
  theme you already use is inherited for free, not reinterpreted.

## Why it works (with stills)

1. ![Default state](stills/01-default.png)
   `01-default.png` — the default state is essentially today's sidebar minus
   More: Budget active, Accounts open with its groups, Reports and Customize
   collapsed. Nobody who never touches a toggle should feel anything changed.

2. ![Active trail collapses to the group](stills/02-active-trail-group.png)
   ![Active trail collapses to the top level](stills/03-active-trail-top.png)
   `02-active-trail-group.png` / `03-active-trail-top.png` — collapse
   anything freely and the highlight climbs to the deepest visible ancestor.
   Viewing HSBC with On budget collapsed lights up "On budget"; collapse
   Accounts too and the highlight moves to "Accounts" itself. You are never
   left without an indicator of where you are, and exactly one row is ever
   lit.

3. ![32 accounts with independent group collapse](stills/04-large-dataset.png)
   `04-large-dataset.png` — the stress case: 32 open accounts across On
   budget and Off budget, plus a collapsed Closed accounts group. Groups
   collapse independently of each other, sync-status dots and balances ride
   along on every row unchanged (yellow pending dots on Capital One and
   Target RedCard, a red failed dot on HSBC), and the "Accounts" header
   stays pinned to the top of the scroll area
   (`position: sticky`) so orientation and the ability to collapse are never
   more than a scroll and a click away.

4. ![Light theme](stills/05-light-theme.png)
   ![Midnight theme with Reports expanded](stills/06-midnight-reports.png)
   `05-light-theme.png` / `06-midnight-reports.png` — light and midnight
   themes, inherited for free from Actual's existing theme variables. No new
   palette, no new tokens — just the existing ones applied to the same rows.

## Constraint checklist

- 3–30+ accounts → independent group collapse + sticky section headers.
- On/off budget distinction → unchanged groups; their filtered views survive
  as "All on budget" / "All off budget" summary leaves.
- Balances & sync status inline → unchanged rows, dots and subtotals kept.
- Themes → all colors from existing theme variables; three themes switchable
  in the prototype.
- Accessibility → parents are real `<button aria-expanded>`, leaves are real
  links with `aria-current`; keyboard-only walkthrough works; collapsed
  sections drop out of the tab order (30 accounts = 1 tab stop when
  collapsed).

## Accessibility, as a selling point rather than a checkbox

This isn't a custom tree widget bolted onto the sidebar — it's the standard
WAI-ARIA disclosure pattern, and that turns out to be a genuine improvement
over today's sidebar, not just a parity requirement:

- Parent rows are real `<button aria-expanded="true|false">` elements; leaf
  rows are real `<a href>` elements with `aria-current` on the active one.
  A screen reader announces exactly what each row does before it's activated.
- Space and Enter toggle a parent without losing focus; Enter follows a link
  as expected. No custom key handling, no surprises.
- Collapsed sections are removed from the tab order entirely. Today, tabbing
  past a 30-account list means 30 tab stops whether you care about the list
  or not. Collapse it in this design and it costs exactly one — the group's
  own toggle. Keyboard users get to skip what they've chosen to hide.
- Focus states use Actual's existing outline treatment and contrast stays
  with the existing theme variables — nothing new to audit.

The prototype backs this up mechanically: 34/34 automated interaction checks
pass, covering the one-rule toggle/navigate split, section independence,
persistence across reload, the active-trail highlight (exactly one lit row
at all times), the full keyboard walkthrough (tab order, Space & Enter on
toggles with focus retention, collapsed sections producing zero tab stops),
semantics (button/aria-expanded parents, a/href leaves, aria-current), the
32-account scale case, the sticky Accounts header, and all three themes.
The underlying tree logic — computing what's expanded, what's a leaf, what
the active trail is — has 11/11 unit tests of its own, independent of the
DOM.

## Trade-offs we accept (deliberately)

- With a single dashboard, Reports costs one extra click the first time
  (state persists thereafter). I considered special-casing a one-dashboard
  user straight to their dashboard, but that reintroduces exactly the kind of
  "it depends" behavior the one-rule model exists to remove. Consistency
  beats special-casing.
- Summary leaves ("All on budget" / "All off budget") add one row per
  expanded group, because the filtered combined-transaction views they
  represent would otherwise have nowhere to live once the group row itself
  becomes a toggle rather than a link. It's a small, deliberate cost for
  keeping a rule with no exceptions.

## Possible v2 (explicitly NOT part of this proposal)

- Filter box above accounts when the list exceeds roughly 15 — useful at the
  high end of the account-count constraint, but not needed to satisfy it and
  not built here.
- Pinned favorite accounts above the groups.

Neither is in the prototype. They're noted here only so reviewers can weigh
whether they're worth a follow-up, not because this submission depends on
them.

## Implementation notes for maintainers

- This is a pure structure/behavior change in the sidebar components; no new
  visual language, no new theme variables, no new dependencies.
- The current "More" toggle (`PrimaryButtons.tsx`) already implements the
  parent-toggle pattern in miniature; this proposal generalizes that same
  pattern to the whole sidebar rather than introducing a new one.
- The prototype's tree logic is deliberately separated from its rendering,
  so it should translate directly into a real component's state management 
  rather than requiring a rewrite from first principles.
