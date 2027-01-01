# Suno test notes

## Short style prompts, 2026-12-31

All 150 style prompts are now one line: two or three plain instrument names (six for Psalm 150), the kind of song, the recording style, the voice, a mood and the tempo. The long versions are in git at commit `8bd9fde`.

- **Why:** the long prompts were tested on 3, 23, 24, 46, 88, 137 and 150. Short prompts were then tested on 23, 24, 137 and 150, with everything else unchanged.
- **Result:** Suno's audio checker called both long-prompt takes of 137 "produced and cinematic" and both short-prompt takes "sparse". 150 also moved from "produced" to "acoustic", with the choir mainly in unison. It found no clear difference for 23 or 24. The other 146 short prompts are untested.
- **Possible model effect:** the two that improved (137, 150) use v6.1-wild; the two that did not (23, 24) use v6.1. Two of each is too few to be sure.
- **Endings:** the checker heard both short takes of 24 and take B of 150 stop before the last line finished.
- **The checker is unreliable on instruments.** It gave different answers about the same take and once called a male voice female. Listen before deciding.
- **Dropped from the style line:** mode names, Hebrew instrument names and room descriptions. Modes remain in the lyric directions.
- **Choir:** the 30 communal psalms ask for a men's choir in unison. The long prompts also allowed octaves and open fifths, and 46 and 150 came back in fuller harmony.
- **Psalm 67 is blocked.** Suno refused it for "copyrighted material", and a new style prompt will not fix that. The chorus probably needs rewording.
- **Psalm 137** lost its last line, "Remember the ash", in some takes.

| Psalm | Long style prompt | Short style prompt |
|---|---|---|
| 3 | [A](https://suno.com/song/8488b7f2-77ff-4c0b-a400-babd6f5fc75e), [B](https://suno.com/song/13cf6313-0860-4b11-a58a-839cf23f0fc9) | |
| 23 | [A](https://suno.com/song/d72cd4f4-6a74-42ed-b465-8c699430498e), [B](https://suno.com/song/535684f7-d809-4418-a15b-a4e614df8735) | [A](https://suno.com/song/4b7a7c6e-cd12-4b4a-af00-dee1fabe0a28), [B](https://suno.com/song/0713c137-30df-4cc6-94b6-6b1dc3b3b7b9) |
| 24 | [A](https://suno.com/song/fda974ed-fab4-405b-8526-38bcfa7988b3), [B](https://suno.com/song/df03b6b6-f654-4dbc-aac2-7dffa9af155e) | [A](https://suno.com/song/eb0943bd-3c42-45cf-8399-1b6a5aadb6e5), [B](https://suno.com/song/28b6cf5e-9c49-4d64-a59d-b0f724978e86) |
| 46 | [A](https://suno.com/song/4d6e1ec5-ec0c-48ea-9d06-3665aa91351b), [B](https://suno.com/song/235ac485-887f-4884-b190-a740713f85e3) | |
| 88 | [A](https://suno.com/song/76ecd2dd-3fa1-4444-968c-81536ef49981), [B](https://suno.com/song/75058ff6-e916-413b-9b31-1161bf504ad1) | |
| 137 | [A](https://suno.com/song/4ce3d1aa-80fe-42e8-bae2-bc67b4ff8ec3), [B](https://suno.com/song/85c4a592-9fa4-42b6-91a9-b0ad5d0c009f) | [A](https://suno.com/song/36e43483-e662-46e5-8af6-3cb8a9b37062), [B](https://suno.com/song/a9dd7655-6d11-4284-afb7-e810d767cf48) |
| 150 | [A](https://suno.com/song/d634da33-28bc-4cf3-b0ff-01b7975f84dd), [B](https://suno.com/song/5f358043-1c06-4618-a1ce-17b41b3ccb3c) | [A](https://suno.com/song/45ded1b5-3776-4875-8aa9-c21487c02ff1), [B](https://suno.com/song/2f036cac-fb49-4fc8-9936-9b799b09de7f) |

## Historical revision, 2026-12-31

This replaces some of the choices recorded further down. Seven were then run in Suno (see above).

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
