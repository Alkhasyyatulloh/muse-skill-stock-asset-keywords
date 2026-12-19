# Muse Skill: Stock Asset Keywords

A medium-tier Muse AI skill for writing titles, descriptions, and ordered
keyword lists for stock photos, illustrations, and vectors in the style
used by Adobe Stock and similar libraries. The goal is findability through
accuracy: describe what is actually in the asset, in the order a buyer
would search for it, without keyword stuffing.

**Tier: Medium.** Beyond a simple keyword list, this skill includes a
visual inventory method, title construction rules, keyword ordering and
grouping, seasonal and commercial-use checks, and a rejection-risk review
for misleading terms, brands, and people.

## When to use it

- You generated or photographed an asset and need a title plus 15-35
  ordered keywords before upload.
- A batch of similar assets needs distinct metadata so they do not compete
  with each other or look like duplicates.
- Keywords were rejected or an asset is not surfacing in search and you
  want a cleaner, more specific set.

Do not use it to disguise the origin of an asset, to tag brands or famous
people who are not present, or to copy a competitor's keyword list.

## Install as a Muse skill

1. Copy this whole folder into your Muse custom skills directory, for
   example `~/workspace/custom-skills/muse-skill-stock-asset-keywords/`.
2. Keep `SKILL.md` at the top level of that folder so Muse can read its
   frontmatter `name` and `description`.
3. Alternatively, open `SKILL.md` and paste its instructions into a chat
   for a single batch.

## How to use

Describe the asset or attach it, and add: medium (photo, illustration,
vector), orientation, intended buyer or use, season if relevant, and any
real location or cultural detail shown. Example:

> Use the stock asset keywords skill. Illustration, flat style: a small
> Indonesian food stall owner accepting a QR code payment from a customer,
> morning market, warm colours, copy space on the left.

Muse returns a visual inventory, three title options, one recommended
title, an ordered keyword list, and a risk check. See `examples.md`.

## Files

- `SKILL.md` - the complete skill instructions Muse follows.
- `examples.md` - example prompts and short sample outputs.
- `LICENSE` - MIT license.

## Guardrails

Tag only what is visible or unambiguously implied. No brand names, no
celebrity names, no unrelated trending terms, no repeated synonyms to fill
a quota, and no promises of approval or sales.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
