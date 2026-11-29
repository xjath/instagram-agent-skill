# Caption framework (copied from the user's Claude doc, 2026-11-29)

Source: the user's doc "Stars N Suites: caption framework"
(https://claude.ai/artifact/FVy1M76Mu2dpRxGExyjmVz), made in another Claude
session and confirmed there on 2026-11-29. The doc is the master copy; this is a
snapshot so this repo's sessions follow the same rules.

## Template

```
[Hook: one or two short sentences, a rating or ranking fact, or the price; a pun is optional] [flag][⭐ or 🔑]

At [venue] in [city], [who opened or runs it], [year opened], [its rating and since when].

[Two or three general facts about the venue or chef: menu, design, signature, awards] [one emoji]

[A little personal detail in first person, with one honest line.]

Worth it? [The recorded verdict.]

Send this to someone you'd take to [city] for a [meal or stay] they won't forget, and follow for more Stars N Suites ⭐🔑

-
📍 [Venue name]: @[venuehandle]
💵 [Price line]
🧾 Paid in full, not hosted
-
#starsnsuites #[venue] #[city] #[michelinstar or michelinkey]
```

Price line, restaurants: `💵 Tasting menu: $X a person, total spent about $Y`
Price line, hotels: `💵 [N] nights: about $Y`

## Rules (from the user)
- Style follows @thefoodfetishist. Emojis are allowed.
- The body is mostly general facts about the venue or chef, not a repeat of the
  script, with a little personal detail and the recorded verdict.
- Nothing that hurts credibility.
- Hotels: no room name, no per-night price, no room count. Total only.
- Restaurants: tasting menu price a person, then total spent, on one line.
- Handles: the venue's handle only, no chef handles, and no city, country or
  flag after it.
- "Paid in full, not hosted" is on every caption, inside the footer, with the
  receipt emoji at the start of the line.
- The ask is send plus follow.

## Patterns from the seven locked captions, confirmed as rules
- Hook: six lead with a rating or ranking fact; Baccarat Hotel leads with the
  price. A pun is optional (Baccarat Hotel: "crystal clear").
- Hook emojis: flag plus ⭐ or 🔑 in five; Atomix has the flag only; Baccarat
  Hotel has 💎 only.
- Body emojis: one or two, each at the end of a sentence.
- Verdict: six have a "Worth it?" line; Providence gives its verdict inside the
  personal paragraph.
- Ask: when the verdict is negative the ask changes (Atomix: "Send this to
  someone who has Atomix on their list").
- Hashtags: four, in the order series, venue, city, then #michelinstar or
  #michelinkey.
- Prices: in dollars, with "about" when the figure is rounded or converted.
- Length at lock: 1,002 to 1,229 characters.

## Locked captions
- Locked on 2026-11-29 (in the other session): Providence, Bulgari Hotel Tokyo,
  Atomix, Banbo, Baccarat Hotel, Le Cinq, Bulgari Hotel Shanghai. Texts saved in `captions.md` (from the user's
  "locked captions" doc, https://claude.ai/artifact/NSXeo6ZPZwuyJSPVK1wiHa).
- Do not change a locked caption unless the user asks. When a caption is
  revised, show the full caption again.

## Open question
- Floor numbers: the Bulgari notes say no floor numbers, but the locked Bulgari
  Hotel Tokyo caption says "the 45th floor". Ask the user before using a floor
  number in a new caption.

## Checks
- Before locking: caption linter READY, 9 of 9 checks; record the humanizer score.
- Before posting: open the tagged profile to confirm the handle, and re-check
  the venue's rating that week.
- The doc names its caption checker as a different GitHub repo
  (Jakeschincariol/instagram-agent-skill at commit d03c56b, caption.py and
  detect.py); this repo carries its own copies under .claude/skills/.

## Differences from this repo (to resolve)
- ig-caption skill default: three hashtags; this framework: four. This framework wins.
- reels/01-providence-la.md has an old caption draft (version 2) that predates
  this framework; the locked Providence caption from the other session replaces it.
