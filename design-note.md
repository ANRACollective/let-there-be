# Let There Be: design note (phase one)

Last updated: 2 December 2026

Name: **Let There Be**. Each world completes the phrase (let there be light, sky, land), and it still works beyond the seven days. Checked on 2 December 2026: no Bible game with this name turned up. "Tov" was ruled out because a Bible reader app already uses it. Earlier working title: Seven Days.

## Purpose

Encourage people to read the Bible and reflect on it, through a game where effort reveals a world. The point of the world is to make people want to explore it. Also a project for learning programming by building.

## Core loop

Read a passage, choose how deep to go, earn light (points), reveal the next part of creation.

## Decisions made

| Area | Decision |
|---|---|
| World (phase one) | Seven days of creation, unlocked one day at a time |
| Unlock cost | 50 points per day of creation (100 felt like too much) |
| Visible change | Each day has ten stages, so something changes every 5 points |
| Session length | 2 to 5 minutes |
| Streak | Gentle: pauses on a missed day, never resets |
| Audience | Public; shared first with friends and family |
| Translation | Berean Standard Bible (public domain, each word linked to its Greek or Hebrew root) |
| Money | Maybe later, so only public domain text is used |
| Passages | Genesis 1 first, then a hand-picked list of famous passages |
| Saving | On the device, no login; accounts later |
| Platform | Web page in the browser, written in JavaScript |
| Characters | None in phase one; the world is named after the player |

## Effort ladder (confirmed)

Each step adds to the one before, so a player chooses how far to climb in a session.

| Step | Points | Running total |
|---|---|---|
| Read the passage | 10 | 10 |
| Tap a word to see its Greek or Hebrew meaning | +10 | 20 |
| Write one line in the journal | +20 | 40 |
| Share the verse | +5 | 45 |

- Sharing scores low so that progress does not depend on forwarding verses to friends.
- Journal points are awarded on completion, not graded for quality.

Pacing: a full session earns 45, so a day of creation takes one or two sessions and all seven days take about eight full sessions.

## Visual direction

Two contrasting parts: a universe to explore, and a handheld device to explore it with.

### The universe (top of the page)

A full-width band of deep space in its own colours (near-black and blues, gold for light), never framed as a box. A pixel-art globe floats in it, drawn on a low-resolution canvas and gently animated. A row of seven worlds below it shows what is still locked; finished worlds can be tapped to revisit.

| Stage | Day one: light | Day two: sky |
|---|---|---|
| 0 | Darkness over the deep | A lit world of water, nothing above it |
| 1 | A spark in the void | Mist rises at the edge of the waters |
| 2 | First light touches the edge of the world | The mist lifts higher |
| 3 | The waters begin to drift | A thin blue line appears: the expanse |
| 4 | Rays stretch across the void | The expanse widens |
| 5 | A crescent of day | The first clouds form |
| 6 | The darkness around the light turns deep blue | More clouds gather |
| 7 | The waters glint | The clouds begin to drift |
| 8 | A halo forms around the world | The sky brightens to blue |
| 9 | Day is almost here | Cloud shadows fall on the sea |
| 10 | Light and darkness are separated | Waters above separated from waters below |

No stars before day four; the void has only faint dust until then.

### The handheld (reading and effort ladder)

Pixel style in the "Handheld" palette: the greens of an old handheld console, chosen because it is vivid and unlike other Bible apps.

| Element | Choice |
|---|---|
| Palette | Four greens (#0f380f, #306230, #8bac0f, #9bbc0f) plus a palest green (#e4efae) used only behind the verses |
| Heading font | Silkscreen ("Tidy") |
| Text font | Courier Prime ("Old typewriter") |
| Verses box | Paler background, dark title bar with the reference, hard drop shadow, boxed verse numbers |
| Edges | Square corners, 3px borders, no soft shadows |

Looks tried and set aside: muted, dreamy, clear, and the pixel palettes night, dawn, sea and parchment. They remain in the prototype under "Change the look".

## Prototype

"Let There Be" (published artifact; the same code is `index.html` in the game folder). Days one and two, the full effort ladder, progress saved on the device.

Readings so far: Genesis 1:1-2, Genesis 1:3-5, John 1:1-5, Genesis 1:6-8, Psalm 19:1-2, Psalm 8:3-4, Psalm 23:1-3, John 3:16. Verse text and word meanings were typed from memory and need checking against a BSB source and a lexicon before sharing.

## Ideas not yet decided

- A change tied to each calendar day the player returns (for example the globe turning), alongside the gentle streak.
- Letting the player look around the world: spin it, zoom in, find a hidden verse.

## Out of scope for phase one

Prayer tracking, accounts, friends, leaderboards, characters, further worlds beyond the seven days, additional translations.

## Design guardrails

- Points reveal a world; they never earn heaven or salvation.
- Missed days are never punished.
- "Levels of heaven" is not used as a progression: the Bible mentions only a "third heaven" (2 Corinthians 12:2), and seven heavens come from non-biblical writings.

## Build order

1. Done: one passage, a "done" button, a points counter.
2. Done: the full effort ladder.
3. Done: day one of creation.
4. Done: progress saved on the device.
5. Done: pixel-art world filling the space band, ten stages per day.
6. Done: day two (sky), eight readings, revisiting a finished world.
7. Next: the gentle streak, checking the verse text, then a first test with friends.
