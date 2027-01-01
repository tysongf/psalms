# Suno test notes

## Historical revision, 2026-12-31

This replaces some of the choices recorded further down. None of these revised prompts has been run in Suno yet.

- **Selah is no longer sung.** The word is gone from every lyrics box, including the bracket directions, where Suno can pick it up. The pause stays as an instrumental interlude marked "no vocals". "Higgaion", "Shiggaion", "maskil" and "For the Chief Musician" were also being sung and are gone. The Selah verse numbers remain in Optional Notes for reference.
- **Stacked harmonies removed.** 120 psalms use a single, undoubled lead with any answering voices in unison. 30 communal psalms keep a men's choir in unison, octaves and open fifths: 24, 29, 33, 46, 47, 48, 66, 68, 81, 87, 95 to 100, 113, 115, 117, 118, 122, 132, 134, 135, 136, 145, 147 to 150.
- **Instruments replaced with ones known from ancient Israel:** kinnor (lyre), nevel (harp or large lyre), asor (ten-string), halil (reed pipe), reed flute, tof (frame drum), shofar and ram's horns, silver trumpets, bronze cymbals, rattles. Bowed strings, oud, santur, hurdy-gurdy, timpani, low brass and glass harp are out.
- **Superscriptions followed.** Psalms 4, 6, 54, 55, 61, 67 and 76 are headed for stringed instruments, so they have no pipes. Psalm 5 keeps its flute (Nehiloth, usually read as wind instruments). In Psalm 137 the lyres stay silent on the willows.
- **Modes:** major, minor, harmonic minor and Phrygian dominant became plain seven-note modes. Tempos are unchanged.
- **Sung words:** modern objects replaced (gavel, boomerang, coins, silk, steel, lantern, glass and similar). Psalm 22:8 was wrong ("pull him down") and now reads "pull him free". Psalm 149 is retitled "Timbrel and Two-Edged Sword".

What is still a guess: no melodies survive from this period, and scholars disagree on the exact form of the nevel and halil and on what Selah means. Tempo, mode and arrangement are modern choices made with period instruments. The lyrics are paraphrases of the ASV, not the text itself.

Test date: 2026-12-28. Three contrasting psalms, each tried as two songs and two spoken word tracks.

## Result

Songs only. Song A won for all three psalms. Spoken word was rejected.

| Psalm | Winner | Length | Runner-up | Model | Variety | Style Influence | Weirdness |
|---|---|---|---|---|---|---|---|
| 23, tender | [Song A](https://suno.com/song/785c9b12-65c8-411e-8999-58099e98284c) | 5:03 | [Song B](https://suno.com/song/ccd9be44-f20b-42ac-a9d2-b2df7bfedb90) | v6.1 | 1 | 76% | 22% |
| 88, bleak | [Song A](https://suno.com/song/739c6543-77a5-4ef7-8696-b48191966c88) | 5:59 | [Song B](https://suno.com/song/c12a5337-490f-4646-b688-7983dd7fbb3a) | v6.1-wild | 2 | 76% | 52% |
| 150, ecstatic | [Song A](https://suno.com/song/64d03c55-f438-414e-a6d4-630007a29265) | 3:39 | [Song B](https://suno.com/song/57816dda-ae54-4eba-9c46-f220bd65ac1c) | v6.1-wild | 2 | 76% | 38% |

All used a male vocal and were saved to the Helium Psalms workspace.

## What Song A had in common

Song A and Song B came from the same request with the same prompt. Suno expands the style text differently for each version, and those expansions are the only visible difference:

| Psalm | Song A expansion | Song B expansion |
|---|---|---|
| 23 | harmonies "stack across the hooks", harmony pads under the chorus | crooning legato, slapback echo |
| 88 | call and response with the choir, "doubled on chorus hooks" | crooning, dry and up-front, choir behind the chorus |
| 150 | nasal and reedy, sustained legato, "doubled hooks widening into" the choir | husky, clipped staccato phrasing |

Doubled or stacked vocals on the chorus hooks appear in every Song A and in no Song B. That is a pattern from three pairs, not proof: some of the difference is chance.

## What changed in the prompts (2026-12-28, partly superseded above)

Applied to all 150 files:

- **Style prompt:** spoken and storyteller wording removed. Added: "Fully sung throughout, lead vocal doubled and harmonies stacked on the chorus hooks."
- **Exclude styles:** "spoken word, narration" added at the front.
- **Lyrics directions:** spoken and whispered sections are now sung, usually low, hushed, or close. "Chanted" sections are now "Sung chant".
- **Suggested settings:** Variety is pinned to 0 (Off) in every file, so Suno uses the style text as written instead of rewriting it. Style Influence and Weirdness are single percentages. Where a file only said "Low", "Medium", or "High", the number is a judgement call.
- **Sub-vibe and arrangement notes:** updated to match.

Titles, models, and every sung word are unchanged. Psalms 23, 88, and 150 use the lyrics sheets that made the winning tracks, with the new hooks line added to the style prompt. The winning tracks were made with Variety 1 or 2 and without that line, so the current prompts will not reproduce them exactly.

## Decisions

- Songs only, no spoken word.
- Variety 0 across the board.
- ~~Keep the stacked hooks line, adopted without a separate A/B test.~~ Reversed 2026-12-31.
- Keep "Sung chant" directions and the long psalms as they are. No further tests planned.

## Watch out for

- **Long psalms may be cut short.** Psalm 88 ran 5:59 and appears to have lost its last word ("friend") and one other line, according to Suno's own audio check. Both Psalm 88 songs stopped at about six minutes, which looks like a limit. By word count and tempo, these 12 are longer still: 22, 37, 38, 39, 51, 69, 78, 89, 102, 106, 119, 139. They may need trimming, a faster tempo, or Suno's extend tool.
- **Spoken word tool:** it used the smaller v6-mini model and dropped the instrument directions, so it did not follow these prompts.

## Cost

One request makes two songs and cost 10 credits. All 150 psalms, one request each, would be about 1,500 credits.
