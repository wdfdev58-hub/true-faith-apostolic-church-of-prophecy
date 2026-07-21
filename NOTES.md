# True Faith Apostolic Church of Prophecy — build notes

## Phase 1 (v1)
Generated via `generate.py`, palette `royal`, theme "african worship apostolic prophetic".
Hero: "True" / "faith." Scripture: Ephesians 2:20.

## Phase 2 (refine — Lovable rebuild)
Source: `https://tfac.lovable.app` (screenshots supplied by operator).

**Brand colours matched to the real TFAC site** (extracted from their compiled CSS
OKLCH tokens and logo):
- `--ink #070B1F` / `--ash #0B1330` / `--coal #10193E` — deep navy backgrounds (was near-black)
- `--ember #1C69E3` — bright royal blue accent (was `#3B6EF5`)
- `--blaze #0D2C99` — deep royal blue (was `#1E3A8F`)
- `--gold #DDB049` — muted amber-gold (was brighter `#F5C542`)
- `--bone #EEF2FB` unchanged

**Logo:** real TFAC crest (navy star + crescent) downloaded from
`tfac.lovable.app/__l5e/assets-v1/.../tfac-logo.png`, trimmed and resized to
`assets/img/logo.png`. It ships with a white backdrop (not transparent) —
mirrors how the original site displays it, in a white rounded badge in nav/footer/intro.

**Photos:** the Lovable site's own imagery (`hero-worship.jpg`, `community.jpg`) is
generic/AI-looking stock (generic filenames, no real church/people match) — not used.
Kept the existing themed Pexels photography already in `assets/img/` (real African
worship/prayer/community photos).

**Real content carried across (from WDF + confirmed by screenshots):**
- Address: G18 Bendel Village, Kuruman, Northern Cape (Times & place + footer + map embed)
- Vision, Mission, and 10 Core Values — verbatim from WDF, new `#vision` and `#values` sections
- Service times confirmed on old site and used as-is: Sunday Worship 09:00, Wednesday
  Bible Study 18:00, Friday Prayer Service 18:00 (was showing 18:30 pre-refine — corrected)
- Ministries: Children's, Youth, Women's, Men's Fellowship (real names from screenshots,
  replacing the generic placeholder ministries)
- Phone number: still a placeholder (`tel:+27000000000`) — not in the screenshots, not invented

**Apostolic/Prophetic identity:** the pinned Ephesians 2:20 scripture moment (already
in v1) got a one-line tie-in ("This is the foundation True Faith stands on...").
Removed the template's leftover fire-metaphor copy ("Fuel the fire", "room at this fire")
since TFAC's identity is the star/crescent crest and cornerstone imagery, not fire.

## Not done / left as-is
Could not get a local headless-Chrome screenshot to render in this sandbox (Chrome
hangs on startup regardless of flags/profile — environment issue, not a site issue).
Verified instead via tag-balance check and careful manual review of the diff.
