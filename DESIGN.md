# トレーニング — DESIGN

Backup record for the Muse space 「トレーニング」
(slug: `zi-zhong-toreninguji-lu-zai-xian-11`). The live space is
the source of truth; this repo mirrors its design so the space can
be rebuilt or rolled back.

## Purpose

Bodyweight training log with a load-based planner: exercise
catalog by family and muscle part, planned/completed sessions,
pain check, and progress reporting. No equipment.

## Hard limits

- Personal training records never go to git/GitHub. Design and
  catalog structure only; no session history, loads, or profile
  data in this repo.

## Design tokens (applied 2026-12-16)

User instruction 2026-12-16: 「デザイン周りのファイルやスキルを
更新したから全部のスペースに適用して」. Values follow the
`design-direction` skill (Open Props naming / Radix Colors /
Carbon patterns, adapted). Applied to the live space the same day;
design only, no feature or data change.

- Spacing: 4px base, eight steps only — 4 / 8 / 12 / 16 / 24 /
  32 / 48 / 64px. No ad-hoc pixel values.
- Type: 16px base, ratio 1.25 — caption 12 / small 14 / body 16 /
  h3 20 / h2 25 / h1 31px, at most six sizes per surface.
  Line-height body ≥1.6, headings 1.3, captions 1.5.
  Weights 400 body / 600 headings+labels / 700 sparingly.
- Radius 4 / 8 / 12px (full only for pills/avatars); borders 1px.
- Touch targets ≥44px; buttons/inputs 40–44px tall; icons
  16 / 20 / 24px. No horizontal overflow at 320px.
- Color: three token layers (primitive → semantic → component);
  components reference semantic tokens, never raw hex.
  Neutrals are Radix slate anchors — light surface #f9f9fb,
  border #d9d9e0, secondary text #60646c, primary text #1c2024;
  dark background #111113, surface #18191b, secondary #b0b4ba,
  primary #edeef0. Dark remaps the same meanings, not an
  inversion of light values.
- Categorical/state color is Okabe-Ito (orange #E69F00, sky blue
  #56B4E9, bluish green #009E73, yellow #F0E442, blue #0072B2,
  vermillion #D55E00, reddish purple #CC79A7) on borders, markers
  and tags only. Body/heading text stays neutral; color never
  carries meaning alone (pair with label, shape, or position).
- Contrast floors in both themes: body text 4.5:1, large text
  and UI boundaries 3:1.
- Both light and dark themes; never locked to light. No required
  or locked font — platform/system stack.

### Recorded deviations (2026-12-16)

- Teal brand accent retained for CTA fills: Okabe-Ito bluish
  green #009E73 cannot reach 4.5:1 under CTA labels. State
  colors still follow Okabe-Ito on borders with neutral text.
- Expressive display numerals (32 / 48 / 64px) retained for the
  one number that matters; UI type follows the 12–31px scale.
- A dark-theme contrast defect in the selected day/month toggle
  (1.86:1) was fixed in the same pass.
