---
name: cantina-prompt
description: Turn a user's text, scene idea, or screenplay excerpt into a Cantina (cantina.com) AI scene-generation prompt that follows Cantina's "Prompting 101" rules — creating a new prompt, correcting/revising one the user already wrote, or recreating a scene or line of dialogue that came out wrong (found by scene number, quoted dialogue, or description, with the user's description of the problem). Asks the user for any detail the rules need that the text does not supply. Before any scene, makes a production sheet listing every location (always described in full in every prompt) and each special outfit a character needs instead of their default look (wardrobe switch, on by default; --no-wardrobe or 'wardrobe off' disables it), marking the scenes where the location or an outfit must change, checks outfits — and locations when the locations switch is on (off by default; --locations or 'locations on') — against a CSV record of what's already been made in Cantina, and writes a creation prompt for each new one; with --create-scenes it creates the missing outfits (and locations, with the locations switch on) in Cantina first (recording them in the CSV), then changes a scene's outfit (or location) only where the script requires it. By default also writes a social-media title, description, caption and tags for each new video; "social off" turns that off. A "full detail" switch (always on for recreated scenes) writes each scene as a fully standalone prompt — location, environment, positions, actions and two-way facing restated for every moment. Use when the user says "cantina prompt", "make a Cantina prompt", "turn this scene/screenplay into a prompt for Cantina", "fix/revise my Cantina prompt", "recreate/redo the scene/dialog where…", or types /cantina-prompt.
argument-hint: "<scene text, a prompt to fix, 'recreate <scene or line>: <problem>', or 'social on|off', 'detail full|standard', 'create-scenes on|off', 'wardrobe on|off', 'locations on|off'; add 'full detail', --create-scenes, --no-wardrobe or --locations to any request>"
---

# Cantina scene prompt builder

Turn the user's text into one or more Cantina scene prompts that follow the rules in
[references/cantina-prompting-101.md](references/cantina-prompting-101.md).

## 0. Load the rules first

Read `references/cantina-prompting-101.md` in full before doing anything else. If it
is missing or empty, stop and tell the user the skill's rules file is missing; do not
write a prompt from guessed rules. Section K of that file (common failures and fixes)
also guides Recreate jobs (step 9).

## 1. Work out the job

From the user's input (`$ARGUMENTS`, or the text they pasted), decide which applies:

- **Create** — prose, an idea, or a screenplay scene: build a prompt from it.
- **Revise / correct** — the text is already a Cantina prompt: keep the user's intent,
  fix every place it breaks a rule, and list what you changed and why.
- **Recreate** — the user wants a scene or part of a video redone because it came out
  wrong ("recreate the dialog where…", "redo scene 2, they're facing the camera"):
  go to step 9.
- **Ready-made sketch** — the input is a `/history-sketch` file (`<event>-sketch.md`
  with a **CANTINA PROMPT** under each shot) and its `<event>-production-sheet.md`.
  Those prompts were already written by these rules: take them and the sheet as they
  are, in shot order, ask nothing that the sheet and cast already settle, and only
  run the step 6 checks and counts (fix and list any prompt that fails). Then go on
  to the output and, with `--create-scenes`, step 10.
- **Social switch** — the input is just `social off` / `social on`: go to step 8.
- **Detail switch** — the input is just `detail full` / `detail standard`: go to step 5b.

Any job can also carry the words "full detail" / `--full` (step 5b) or "no social" /
`--no-social` (step 8) for that request only.

- **Create-scenes switch** — `--create-scenes` (or "create the scenes in Cantina") in
  the input means: after the normal output, enter the scenes in the user's Cantina
  editor through their browser (step 10). `--no-create-scenes` skips it. The input
  `create-scenes on` / `create-scenes off` alone sets `create_scenes` in `config.json`
  (default `false`), says which it is now, and stops.
- **Wardrobe switch** — **on by default.** `--no-wardrobe` (or "no wardrobe") in the
  input turns wardrobe handling off for that request; `--wardrobe` turns it on.
  The input `wardrobe on` / `wardrobe off` alone sets `wardrobe` in `config.json`
  (default `true`, also if the key is missing), says which it is now, and stops.
  **When it's on,** only **special outfits** are handled (step 3b): characters in
  their default look get nothing. **When it's off,** characters keep their default
  Cantina look: no wardrobe question, no Wardrobe table, no outfits created or
  selected.
- **Locations switch** — **off by default.** It controls only *making and selecting
  locations in Cantina* (the location registry, creation prompts, and the location
  setup and selection in step 10). `--locations` (or "with locations") turns it on
  for that request; `--no-locations` turns it off. The input `locations on` /
  `locations off` alone sets `locations` in `config.json` (default `false`, also if
  the key is missing), says which it is now, and stops. **Either way, every prompt
  still describes its location in full**, and the production sheet still lists the
  locations so every scene uses the same words.

A screenplay with several scenes (several sluglines, e.g. `INT. KITCHEN - NIGHT`) gets
one prompt per scene unless the user asks otherwise, and any scene that is too big for
Cantina's limits is split further (step 4b). Cantina's limits always beat a user's
request for fewer prompts. Keep scenes in order and keep each
character's description identical across scenes so they stay consistent.

Also decide the **prompt type**: an HQ video scene (the default for screenplays and
scenes), or a selfie in chat (opens with the word "selfie"). Ask only if unclear.

## 2. Pull out the scene elements

Extract everything the rules in the reference file ask for:

- **Cast:** every character in view, and their exact Cantina character name for the
  `@` tag (screenplay names like `MAYA` are not necessarily the Cantina names)
- **Action and dialogue**, in time order: who does what, who says each line, to whom,
  and how it is delivered
- **Who is in view** and **which way each character faces**
- **Location**, specifically
- **Tone and environment:** mood, sounds, light, weather, time of day
- **Moment changes:** new sluglines, time jumps, or place changes inside the scene
- Optional layers when the text gives them or the user wants them: wardrobe, camera
  (shot, angle, cuts, focus shifts, moves), lighting, color/atmosphere, finish

## 3. Ask for what is missing — never invent it

**Required — always ask when the text doesn't settle it:**

1. The exact Cantina character name to tag for each character (`@Name`). Always confirm
   these unless the user already wrote them as `@` tags.
2. The location, if not named or too vague ("a room" → which room, what's in it?).
3. Tone/environment, if none is given (offer a default built from the scene's mood).
4. Delivery for any dialogue line where how it's said matters and isn't clear.
5. Whether listeners are in view, when a character speaks and it's unclear (step 4).
6. **Wardrobe** (when the wardrobe switch is on, the default): which characters need a
   **special outfit**, different from their default Cantina look, and in which
   scenes, when the script implies one but doesn't describe it (a swimsuit at the
   beach, a basketball uniform, a costume). Offer a suggested outfit for each. Don't
   ask about characters who just wear their default look.

**Optional — offer, don't require:** camera direction, lighting, color grade,
finish. Ask once in the same message, e.g. "Want camera direction (cuts, push-ins), or
should I leave the camera to Cantina?"

For each item the text does not answer, ask the user. Ask all missing items in **one** message, numbered, each with a short suggested
default the user can accept ("2. Time of day? (default: daytime)"). Use the
AskUserQuestion tool when the choices are few and clear; otherwise ask in chat.

Do not ask about things the text already settles, and do not ask about optional details
unless leaving them out would make the prompt break a rule. Wait for the answers before
writing the final prompt.

## 3b. Production sheet: every location and every special outfit (always, before any prompt)

Build this sheet **before writing any scene prompt**, for Create jobs (and for
Recreate jobs, reuse the sheet already made for that video). The prompts are then
written from it, and step 10 sets these up in Cantina before it makes any scene.

If a sheet from an earlier episode of the same series is in this conversation or in a
file the user points to, reuse its locations and outfits word for word and only add
what's new, so the series looks the same from episode to episode.

**Locations.** One row per distinct place (two scenes in the same hallway share one
row; a different room is a new row):

| ID | Location name | Description (used word for word in every prompt) | Time / light | Scenes | Status |
|---|---|---|---|---|---|
| L1 | Food truck counter | A silver food truck parked by a beach boardwalk, menu board lit up, a line of customers on the sidewalk | Late afternoon, golden sun | 1a–1c | New |

- **Location name:** short, 2–5 words, unique in the sheet. With the locations
  switch on, this is the name step 10 gives the location in Cantina.
- **Status** column only with the locations switch on. With it off (the default),
  the table is just the list of places and their exact wording for the prompts:
  no registry check and no creation prompts for locations.

**Wardrobe** (when the wardrobe switch is on, the default). One row per **special outfit**
only: a character in their default Cantina look gets no row. A character who changes
into several special outfits gets one row per outfit, each with its own ID. Reuse an
outfit already made (in this sheet or the CSV) instead of adding a new row when the
character wears the same thing again:

| ID | Character (tag · display name) | Outfit (used word for word in every prompt) | Scenes | Status |
|---|---|---|---|---|
| W1 | `@Rosa` · Rosa | Yellow apron over a black T-shirt, red bandana, gold hoop earrings | 1a–1c | Exists |
| W2 | `@Rosa` · Rosa | Green sequined dress, silver heels | 2a | New |

- Name colors, garments and one detail that stands out; skip brand names.
- Only tagged characters get rows. Untagged extras stay one plain phrase in the
  prompts.

**Scene map.** One row per scene prompt. Plan the splits (step 4b) first, so the map
lists the final scenes. **Change** says what step 10 must switch at that scene,
compared with the scene before it:

| Scene | Location | Characters → outfit | Change |
|---|---|---|---|
| 1 | L1 Teddy's living room | Teddy default | — (first scene: set L1) |
| 2 | L2 Beach | Teddy W1 swim trunks | Location → L2; Teddy → W1 |
| 3 | L2 Beach | Teddy W1 swim trunks | none |
| 4 | L1 Teddy's living room | Teddy default | Location → L1; Teddy → default |

(Example script: Scene 1, Teddy says "Let's go to the beach". Scene 2, Teddy is at the
beach in swim trunks: "It's too cold today". Scene 3, Teddy builds a sand castle at
the beach in his swim trunks. Scene 2 changes both; scene 3 changes nothing.)

- "default" means no special outfit: the character's own Cantina look.
- **Change** is "none" when the place and every outfit are the same as the scene
  before. A change back to default counts as a change ("Teddy → default").
- A character who first appears in a scene, already in a special outfit, counts as a
  change for that character.
- Without the wardrobe switch, leave out the outfit column and outfit changes.
- Without the locations switch (the default), the Location column stays (it tells
  the prompts which place to describe), but leave location changes out of
  **Change**: step 10 doesn't select locations then, since each prompt already
  describes its place.

**Rules:**

- Every scene has exactly one main location (the place it opens in). A scene that cuts
  to a second place lists it too ("L1 → L3"), and step 10 selects the first one.
- With the wardrobe switch on, every tagged character in a scene is either
  "default" or has exactly one special outfit in that scene.
- In the prompts, use the location description and the outfit words **exactly as in
  the sheet**, never reworded, so every scene matches.
**Check the registry.** The skill keeps a record of every location and outfit already
made in Cantina, in this skill's folder:

- `library/locations.csv` — `location_name, description, time_light,
  cantina_card_name, source, created, episodes` (used only when the locations
  switch is on)
- `library/wardrobe.csv` — `character_tag, character_name, outfit_label,
  description, cantina_card_name, source, created, episodes` (used only when the
  wardrobe switch is on)

For each row of the sheet, look for a match in the CSV (same place or same character
and outfit; the wording doesn't have to be identical). Mark each sheet row in a
**Status** column:

- **Exists** — found in the CSV. Use the CSV's description in the prompts word for
  word (it's what Cantina has), and note its `cantina_card_name` so step 10 can find
  the card.
- **New** — not in the CSV. It needs a creation prompt (below).

**Creation prompts (for every New row).** Write the exact text to type into Cantina's
"Describe a new location…" or "Describe a new wardrobe…" box:

- **Location** (locations switch on only): `<description>. <time/light>. Empty, no people.`
  Example: `A silver food truck parked by a beach boardwalk, menu board lit up, a line
  of customers on the sidewalk. Late afternoon, golden sun. Empty, no people.`
  (Drop "Empty, no people" when people are part of the place, like a crowd.)
- **Outfit:** `<Character display name>'s outfit: <outfit words>. Clothing only, laid
  out on a plain white background.`
  Example: `Rosa's outfit: yellow apron over a black T-shirt, red bandana, gold hoop
  earrings. Clothing only, laid out on a plain white background.`

Only step 10 (or the user telling you they made them by hand from these prompts)
adds rows to the CSVs; writing a script alone doesn't, since nothing exists in
Cantina yet. When the user says they made some by hand, record those rows then.

List them under a **Creation prompts** heading in the sheet, each labeled with its ID
(L1, W2…), in a code block so they can be pasted by hand too.

- Save the sheet as a Markdown file next to the user's work, named
  `<episode or video title>-production-sheet.md` (in the working directory unless the
  user says where). Step 10 and later Recreate jobs read it from there.

## 4. Speaker / listener facing rule (always applies)

Whenever one character speaks to other characters who are also in view, the prompt must
say explicitly that:

- the **speaker faces the listener(s)**, and
- **each listener faces the speaker**.

Write it into the prompt in plain words for every line or exchange (e.g. "Maya turns
to face Leo and Ana as she speaks; Leo and Ana face Maya, listening."). When the speaker
changes, update the facing for the new speaker and listeners.

Only skip or change this when the screenplay or the user says otherwise (e.g. "she says
it without looking up", "he speaks with his back to them", a voice-over, a phone call,
or a speaker who is off-screen). If it is unclear whether the listeners are in view,
ask in step 3.

## 4b. Fit each scene inside Cantina's limits (split where needed)

Cantina fails a scene (one prompt = one generation) that goes over any of these:
**6 unique tagged characters**, **3 dialogue turns**, or **50 words of dialogue**
(see section J of the reference file). Plan the scene list before writing:

1. **Untag the extras first.** Tag only characters who speak or do a specific action
   in that scene. Everyone else in view becomes untagged background ("the other
   students", "the class"). A tagged character who just sits and listens in a given
   scene is an extra *in that scene*, so leave them untagged there.
2. **Lay out the beats** in order: each dialogue turn (speaker + word count) and each
   tagged action, with the moment changes ("Cut to…", new place) between them.
3. **Walk the beats and start a new scene** as soon as adding the next beat would
   give a 4th turn, push dialogue past 50 words, or bring in a 7th unique tag.
   Prefer to split at a natural break that comes earlier: a location change, a
   "Cut to…", or a change of speaker. Never split in the middle of a sentence of action.
4. **Merge same-speaker quotes** in one moment into a single turn when that saves a
   turn: move the action in between to before the line ("@B forces a calm smile and
   says nervously: 'I'm just playing. Nothing happened. What clown is saying that?'").
   Keep the speaker's words; only join them.
5. **One line over 50 words:** split it at a sentence break into two scenes, and
   continue the second one with the same speaker, place and facing. Tell the user.
6. **Make each split scene stand alone.** Cantina doesn't carry anything between
   generations, so every scene restates its location, who is in view and the facing,
   and its own tone line. Open a continuation with its action, e.g. "@A, still at the
   podium facing the class, continues: '…'".
7. **Label the scenes** in order (1, 2, 3…, or 2a/2b for a split of the user's scene 2)
   so the user can see where you split and why.

## 5. Write the prompt

Follow the structure, order, syntax and wording rules in the reference file exactly.
Keep the user's story, dialogue and characters; change only what the rules require or
what the user's answers supply. Write it as one flowing prompt, in this order:

1. **Cast and opening action** — lead with the action; group characters who share it:
   `@A and @B lean on the counter of their food truck.`
2. **Facing + dialogue and delivery**, beat by beat, with an `@` tag on every action and
   line: `@A turns to face @B and says, grinning: "Line." @B faces @A, listening.`
3. **Location**, specific: `A silver food truck by a beach boardwalk, menu board lit up.`
4. **Specific moments** as their own sentences: `@B drops a whole tray of fries.`
5. **Moment changes** marked: `Cut to…`, `Later that night…`, `Back at the apartment…`
6. **Tone and environment** — sounds, mood, light, weather, time of day.
7. **Style stack last**, only if used: camera, lighting, color grade, finish.

Take each scene's location description from the production sheet (step 3b), word
for word. With the wardrobe switch on, also take each special outfit's words from the
sheet and mention it at that character's first appearance in the scene; characters in
their default look get no outfit words.

Turn screenplay conventions into plain prompt language: sluglines become the location
and time of day, parentheticals become delivery, action lines become stacked verbs.
Drop scene numbers, `CONT'D`, `V.O.`/`O.S.` markers (but use them to judge facing).
Use concrete wording; replace vague phrases with specific ones from the user's text or
answers.

## 5b. Detail level: standard or full (standalone)

Cantina reads each prompt, and each moment inside it, on its own. Gaps — a "Cut to…"
with no location, "still at the desk" with no desk described, a listener whose facing
isn't stated — let it guess, and the guess is often wrong. **Full** detail closes every
gap.

**Which level applies** (first match wins):

1. The input says so: "full detail", "standalone", "detailed", `--full` → full;
   "standard detail", "short", `--standard` → standard.
2. **Recreate** jobs (step 9) → full, always, unless the input asks for standard.
3. `"detail"` in `config.json`: `"full"` or `"standard"` (default `"standard"`, also if
   the file or key is missing).
4. **Turning it on or off for good:** when the input is just `detail full` /
   `detail standard`, set `detail` in `config.json`, say which it is now, and stop.

**Standard** is everything in steps 4–5. **Full** adds, for *every moment* of the scene
(the opening and each "Cut to…", "Later…" or flashback):

- **Location, restated in full** at the start of the moment: the place, what's in it
  and where ("a school music classroom: upright piano at the front facing the class,
  rows of student chairs, posters of musical notes on the walls"), and the time of day.
  Never "the same room", "back in the classroom", or "still there" on its own.
- **Environment from earlier in the conversation, carried over word for word:** any
  light, weather, sounds, wardrobe or props already given for this place or character
  in earlier scenes or answers, so the scene looks the same without relying on them.
- **Who is in view and where:** every tagged character with their position ("@A sits
  on the edge of the teacher's desk on the left; @B stands by the door on the right"),
  and the untagged extras in one clause ("the other students sit at their desks").
- **What each tagged character is doing** at that moment, even if it's just "listening"
  or "standing still with arms crossed". No one in view without an action.
- **Facing on every line, both ways, by name:** "@A faces @B and says…: '…'
  @B faces @A, listening." With three or more people, name every listener, including
  untagged ones ("@C and the other students face @A"). Voice-over, phone or
  off-screen speakers say so explicitly ("is heard off-screen; no one on screen
  speaks").
- **Who is silent:** after each line, characters in view who must not speak say so
  ("@B stays silent"), so the lips move on the right person.
- **No pronouns or carry-over words** where a tag or noun fits: no "he", "they",
  "again", "the same", "as before".
- **Camera per moment:** the shot for each moment ("medium two-shot from the side,
  both in profile"), so framing isn't left to chance — unless the user said to leave
  the camera to Cantina.
- **Tone line per moment:** sounds, light and mood for each moment, not once at the end.

Full detail adds words to the prompt but not to the dialogue, so the step 4b limits
(tags, turns, dialogue words) are unchanged. Keep each added sentence short and
concrete. Label full-detail prompts `(full detail)` after the scene name.

## 6. Check before handing it over

Run the **Checklist** at the end of the reference file against each prompt and fix
anything that fails. Confirm the facing rule from step 4 is stated for every exchange
where it applies (untagged listeners count too: "the other students face @A").

Actually count, for each scene: unique `@` tags, quoted lines, and words inside the
quotes. If any count is over the limit, go back to step 4b and split again.

For a **full detail** prompt, also check every moment against the step 5b list:
location restated, everyone in view placed and given an action, facing both ways on
every line, silent characters named, no pronoun or "same/again/still" standing in for
a description, camera and tone given per moment.

## 7. Output

Give the user, in this order:

0. The **production sheet** (step 3b): the Locations table (Exists/New status only
   with the locations switch on), the Wardrobe table with its Exists/New status (when
   the wardrobe switch is on), the Scene map, and the creation prompts for every New
   item, plus the path of the saved file.
1. The finished prompt(s) in a fenced code block each, labeled by scene, ready to paste
   into Cantina. Under each label, one line of counts, e.g.
   `4 characters · 3 turns · 47 dialogue words`.
2. Where you split one of the user's scenes, one line saying where and which limit
   forced it.
3. For a revision: a short bulleted list of what changed and which rule required it.
4. Any assumptions you made from defaults the user accepted.
5. A one-line reminder to check each action in Cantina's Script view before generating,
   and to change cast, actions, locations or sounds together, then generate once.
6. The **social post** (step 8), when the switch is on and the job is Create.
7. When the prompts are at standard detail, one line: "If a scene comes out wrong, ask
   for it again with `full detail`."
8. When the create-scenes switch is on (step 10): the one-line start notice from step
   10.1, after everything above; then step 10 runs.

## 8. Social post: title and description (automatic, can be switched off)

**The switch.** Read `config.json` in this skill's folder. `"social_post": true` (the
default, and what to assume if the file is missing or unreadable) means: write the
social post after the prompts of every **Create** job. Skip it for Revise and Recreate
jobs unless the user asks for it.

- **Per request:** "no social", "no title", "skip the description" or `--no-social`
  in the input skips it this time; "with social", "add a title" or `--social` adds it
  this time even when the switch is off or the job is a Revise/Recreate.
- **Turning it on or off for good:** when the input is just `social off` / `social on`
  (or "turn off/on the titles and descriptions"), set `social_post` in `config.json`
  to `false` / `true`, say which it is now, and stop. Write no prompt.
- One line under the post reminds the user of the switch, e.g.
  "Turn these off with `/cantina-prompt social off`."

**What to write.** One post for the whole video (all its scenes together), not one per
scene, written from the story rather than from the prompt text:

1. **Title:** 3 options, the recommended one first. At most 100 characters each (the
   YouTube limit). If the user has a series name and episode number in this
   conversation, use the form `<Series> Ep. <n>: <hook>`.
2. **Description:** 3–6 short lines: the setup, the hook, and a line that teases the
   ending without giving away the twist or punchline. Then the series line, if any.
   End with 3–5 hashtags.
3. **Short caption** (TikTok / Instagram / Shorts), at most 150 characters, with 1–2
   emoji.
4. **Tags:** 8–12 comma-separated search tags.

**Rules for the post:**

- Keep the twist hidden (no emoji or word that gives it away). Mention the twist in a
  note to the user when it's easy to spoil.
- Use only names from the story (character names as the story says them, not the
  `@` handles). No real brand, company or celebrity names; no song lyrics.
- Add one reminder line: the video is AI-generated, so answer **Yes** to YouTube's
  "altered or synthetic content" question, and pick the audience setting yourself
  ("made for kids" turns off comments).

## 9. Recreate a scene or part

The user asks to redo a piece of a video that came out wrong, naming the piece and the
problem, e.g. "recreate the dialog where he said hello. Characters are all standing
facing the camera and not each other when talking."

**1. Find the piece.** The user can point to it in any of these ways:

- a **scene label or number** ("scene 2b", "the second scene");
- a **line of dialogue**, quoted exactly or roughly ("where he said hello", "the
  'let's jump him' part"): match it against the quoted lines, ignoring case and
  punctuation, and pick the closest;
- a **description** of the moment ("the part where he falls off the rope").

Look for it in the prompts written earlier in this conversation, or in a prompt or file
the user pasted or attached. If it matches more than one place, or nothing, show the
candidates (scene label + the line) and ask which one. If there is no source prompt at
all, ask the user to paste the scene's prompt. Never rebuild a scene from memory.

**2. Name the cause.** Turn the user's description of the problem into what in the
prompt let it happen. Common problems and fixes:

| Problem in the video | Fix in the prompt |
|---|---|
| Characters face the camera, not each other | State facing for speaker *and* every listener on that line; add "they face each other in profile, not looking at the camera"; add a side-angle two-shot or over-the-shoulder shot to the style stack |
| The wrong character says the line / lips move on the wrong person | Tag only the speaker on that line; add "@B stays silent, listening"; put the speaker's action right before the quote |
| A character is missing or appears twice | Tag them in the opening action and on every action; describe their position ("stands on the left") |
| An untagged extra steals the scene | Keep extras in one plain clause ("the other students sit at their desks") |
| A line is rushed, cut off or skipped | Fewer beats in that scene: split it so the line has its own scene, and cut turns or actions around it |
| An action doesn't happen | Give it its own sentence with stacked verbs, right where it happens in the sequence |
| Wrong place, time, look or mood | Make the location, light and tone lines concrete; repeat the same wardrobe words as the other scenes |

If the user's description does not say what is wrong clearly enough to fix, ask one
question about it, with your best guess as the default.

**3. Write the recreated prompt.** By default, recreate only the **part** the user
named, as its own short standalone scene they can cut into the video: the same
location, cast, wardrobe, light and tone wording as the original scene, so it matches,
plus just enough of the action before the line to set it up. Recreate the **whole
scene** instead when the user asks for it, or when the problem runs through all of it.
Keep the user's dialogue word for word. Write it at **full detail** (step 5b) unless
the user asks for standard: the original scene may have relied on things said earlier
in the prompt or in another scene, and that is often why it went wrong. Apply the
facing rule (step 4), the limits (step 4b) and the check (step 6) as usual.

**4. Output:** the recreated prompt in a code block, labeled after the original
(e.g. `Scene 2 (redo)` or `Scene 2 — "There he is" (redo)`) with its counts line;
then a short list of what changed and how each change fixes the problem; then the
Script view reminder. No social post unless the user asks.

## 10. Create the scenes in Cantina (switch, off by default)

Runs only when step 1 found `--create-scenes`, or `config.json` has
`"create_scenes": true` and the input does not say `--no-create-scenes`. Never runs on
its own for Revise jobs unless asked. It uses **Claude in Chrome** (the user's own Chrome,
where they are signed in to Cantina). Load its tools in one ToolSearch call first:
`select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__find,mcp__claude-in-chrome__form_input,mcp__claude-in-chrome__get_page_text`.
If the extension is not connected, say so and stop here; the prompts are already
delivered.

**1. Say it's starting, then go.** After the normal output (step 7), write one line:
"Starting in Cantina: a new video with Scene 1, then N more scenes (each may use
Cantina credits)." Then start right away; don't wait for a reply. The user must
already be signed in to cantina.com in Chrome: never type their password or codes.

**2. Create a new video with Scene 1.**

1. Call `tabs_context_mcp` (with `createIfEmpty: true`). Use this session's
   cantina.com tab if there is one; otherwise navigate a tab of this session's group
   to `https://cantina.com/create-video` (or click **Create Video** in the left nav).
2. If a sign-in page shows instead, stop and ask the user to sign in in that tab and
   say "continue".
3. **The Create Video page** (learned Dec 2026): a list of the user's videos (tabs
   "All videos" / "Drafts", a **New video** button top right) and, at the bottom, the
   **composer**. Unlike the editor, the composer *is* in the accessibility tree
   (`read_page` with `filter: "interactive"`): a textbox **"Imagine anything. Type @
   to add characters."**, buttons **Characters**, **Wardrobe**, **Locations**,
   **Objects**, a chip per character already added (e.g. "Belle", with "Assign a
   wardrobe"), and **Generate**. When collapsed it shows as one line of text with a
   round arrow button; click the text to open it. Don't use its Wardrobe/Locations
   buttons: locations and outfits are set up from the editor (step 3c).
4. **Clear leftovers.** The composer can still hold an earlier draft's text and
   character chips. Click the textbox, press `ctrl+a`, then `Delete`, and check with
   `read_page` that the textbox is empty and no character chips are left. If a chip
   won't go away, stop and ask.
5. **Type Scene 1's prompt** exactly as in its code block, following the typing rules
   below (character chips by typing `@` + handle and Enter at each character's first
   mention, text in pieces of about 150–200 characters, curly quotes for dialogue).
   Take a screenshot and check the whole prompt is there, including its end.
6. Click the composer's **Generate** (find it by name, `read_page`).
7. Wait for the new video's **Open the editor** button (check every few seconds with
   `find` "Open the editor" and a screenshot, up to ~3 minutes), click it, and wait
   until the editor shows the timeline and the **+** button. Do not navigate away
   from the editor after that.
8. Report one line: "New video created with Scene 1."

On the first run, check that steps 6–7 happen as written (what Generate opens, where
**Open the editor** appears, how long it takes) and correct this list if not.

**Resuming** after a stop: if the video already exists, don't make another one. Click
**Videos** in the left nav (the URL `/videos` is a 404), open the top draft edited
minutes ago, check its Script view matches the scenes made so far, and carry on from
the scene where it stopped.

**3. Learn the controls once.** No coordinates are stored in this skill; the controls
are found on the live page each run:

- **Add-scene button:** `find` "add scene" / "new scene" / "+", or `read_page` with
  `filter: "interactive"` and look for a button named "+", "Add", "Add scene" or with
  a plus icon. Confirm with a screenshot (zoom if needed).
- After the first click, find the **prompt box** in the panel that opens (a textarea
  or contenteditable) and the **create button** (named "Create scene", "Create clip",
  "Create" or similar).
- If a control can't be told apart with confidence, stop and ask the user to point at
  it (describe where it is, or hover it), then continue. Remember the refs/labels for
  the rest of the run, but re-check them with `find` before each scene, since refs can
  change after the page updates.

**What the Cantina editor is known to do (learned in testing, Nov 2026):**

- Claude in Chrome can't see tabs the user opened themselves. Work in this session's
  tab group (the user's sign-in carries over).
- The + is the white square at the right end of the timeline. Its position moves when
  the window resizes or the side panel opens, so take a screenshot before every click.
  A wrong click selects a clip instead, and typing then goes to the page; check
  undo/"Saved" afterwards to confirm nothing changed.
- + opens a "New clip" panel: a "Describe the clip…" box and a **Create Clip** button.
  It is not in the accessibility tree, so click it by screenshot coordinates and
  confirm the panel is open before typing.
- A pasted `@handle` stays plain text. To link a character, type `@` + their handle
  in lowercase (e.g. `@mrsrivera0000000`), wait 1 s for the picker, check the top
  match, then press Enter. The chip adds its own trailing space.
- **Every chip adds a cast card**, and repeated chips add duplicate cards. Chip each
  character only at their **first mention**; after that, write their Cantina display
  name as plain text (e.g. "Mrs. Smith", "Duke", "Baddie").
- Typing a long prompt in one go froze the editor. Type in pieces of about 150–200
  characters. Type dialogue with curly quotes (“ ”): they need no escaping, so a
  whole scene (chips, text pieces, screenshot) fits in one `browser_batch`. Straight
  double quotes must go in separate `computer` `type` calls (the batch rejects
  escaped quotes).
- If the page turns grey or a batch loses its connection, take a screenshot. If it's
  frozen, navigate to the editor URL without `?versionId=…`; created clips are kept,
  and the + moves to the far right of the timeline until the side panel opens.
- After Create Clip, the new clip shows "Generating…" and the + disappears. It
  takes about 30–80 s to come back.
- A character's Cantina display name can differ from their handle (e.g.
  `@taco00000000` is "Nacha"). Read the name in the picker and use that name for
  later plain-text mentions.
- Adding a clip after the user has pressed Generate can move the editor to a new
  video ID (a new version). Keep working in that tab.
- **Video length:** the user wants finished videos of **3 minutes at most**. Each
  scene becomes about 10–20 s of video (but Scene 1, entered from the
  create page, can come out much longer: 47 s for a 38-word Scene 1). After Scene 1,
  plan on about 10–11 s per scene (13 scenes added 2:18 in testing). Before step 4, check the current length on
  the timeline and the number of scenes left. If they would push it past 3 minutes,
  ask which scenes to add.

**3c. Set up every location and outfit before making any scene.** Read the production
sheet (step 3b). Nothing in step 4 starts until this is done:

Do it in this order: **all outfits (and locations) first, then the scenes.** Outfits
are part of this when the wardrobe switch is on (the default), and only the special
outfits in the sheet's Wardrobe table; never create one for a character in their
default look. **Locations are part of this only when the locations switch is on**
(off by default). With it off, skip every location step here and in step 4: don't
search, create, select, check or fix locations in Cantina, and don't touch
`library/locations.csv`. Each prompt's own location description does the job. If
both switches are off, skip 3c entirely and go to step 4.

1. **Check what's already made.** Re-read `library/locations.csv` and
   `library/wardrobe.csv` (step 3b already marked each sheet row Exists or New).
   - **Exists:** add it to this video from the library (search its
     `cantina_card_name` in **Search your locations/wardrobes** and click the card).
     If the search finds nothing, treat it as New and fix the CSV row afterwards.
   - **New:** before creating it, still search the Cantina library once (by the
     location name, or the character's name plus the main garment), in case it was
     made outside this skill. If a card clearly matches, use it and add it to the CSV
     with `source` = `library`.
2. **Create every New item** with its creation prompt from the sheet, typed exactly
   into **Describe a new location…** / **Describe a new wardrobe…**, then the send
   arrow (see "How to set up each location/outfit" below). These are free, so don't
   stop to ask. Wait until the new card appears.
3. **Record each one in the CSV right away**, before moving on, so a stopped run
   doesn't lose track: one row with the sheet's name/label and description, the
   card's name as Cantina shows it (`cantina_card_name`), `source` = `new` or
   `library`, today's date in `created`, and the episode title in `episodes` (for an
   existing row, just add the episode title to `episodes`, separated by `; `).
4. Take a screenshot after each one and confirm it now shows in the video's
   Locations or Wardrobes panel.
5. Report one line: "Set up M outfits (and N locations, with the locations switch on) (X new, Y already made)."
6. **Fix Scene 1.** It was made before the setup, so open its clip (first in the
   timeline) → **Visuals**, and set any special outfit (and, with the locations
   switch on, its Location) to the scene map's choices the same way as step 4.6
   (thumbnail → **Apply**). Skip this if Scene 1 has no special outfit and the
   locations switch is off.
7. Only then go on to step 4, where every scene gets its location and outfit cards
   selected before **Create Clip**.

If a location or outfit can't be created (no control found, an error, a limit), stop
and ask. Don't start making scenes with part of the setup missing.

**Where the location and wardrobe controls are (shown by the user, Dec 2026):**

- They are only in the **video editor** (the screen with the timeline and the +),
  so setup happens after Scene 1 exists, from the editor. Not from the create page,
  and not from inside the + "New clip" panel.
- None of these panels are in the accessibility tree: work from screenshots and
  click by coordinates, taking a fresh screenshot before every click (positions move).
- **Bottom toolbar** (centered under the timeline), left to right after play/time:
  Characters (people icon), **Locations** (mountain icon, tooltip "Locations"),
  **Wardrobe** (T-shirt icon), Objects (shapes icon), then scissors, captions, image,
  text, music, zoom slider, undo/redo, **Generate**. Never click Generate.
- **Locations button** → panel "Locations · N location(s)": one card per location
  already in this video, an **Add new location** card, and **Done** (top right).
  - **Add new location** → panel "Add location · N in your library": back arrow,
    **Done**, a **Search your locations** box, the library as picture cards with
    names, and at the bottom a **Describe a new location…** box with an image button
    and a send arrow.
- **Wardrobe button** → panel "Wardrobes · N wardrobes": one card per outfit in this
  video, named like "Belle avatar wardrobe" (several cards can share a name), an
  **Add new wardrobe** card, and **Done**.
  - **Add new wardrobe** → panel "Add wardrobe · N in your library": back arrow,
    **Done**, a **Search your wardrobes** box, the library cards (named like "tyrone
    wardrobe", "Mrs. Smith wardrobe", "Twizz avatar wardrobe", or a description), and
    a **Describe a new wardrobe…** box with an image button and a send arrow.
- The + "New clip" panel shows, under the prompt box, the video's **Characters**,
  **Locations**, **Wardrobes** and **Objects** as cards. These are what the video
  already has. **A clip gets its location and outfits by clicking their cards here**
  (confirmed by the user), before clicking **Create Clip**. Scroll inside the panel to
  reach Wardrobes; scroll back up to the prompt box afterwards.
- **A clip's own Visuals panel** (shown by the user, Dec 2026) is where to *see* and
  *change* which location and wardrobe a clip has:
  1. Click the clip's thumbnail in the timeline. A panel opens on the right with the
     tabs **Visuals** and **Script** at the top left and "Clip N of M" at the top
     right. Click **Visuals**.
  2. Visuals shows, top to bottom: **Opening frame** (an image, with a "Describe
     edits to this image…" box under it — don't use it), **Location** (one row with
     the selected location's name, e.g. "White House Map Room"), **Wardrobe** (one
     row per character in the clip, showing the character's name, e.g. "Belle"),
     and **Objects**.
  3. Click the **Location** row: a "Location" pop-up opens over the video with a large
     preview of the current location and its name, "N options", and an **In this
     project** row of thumbnails. **The selected one has a check mark** in its top
     right corner. Click another thumbnail to choose it, then **Apply** (purple
     button, bottom right). **+ New location** (bottom left) makes a new one from
     here. The **×** at the top right closes it without changes.
  4. **Wardrobe works the same, per character** (confirmed by the user): click the
     character's name under **Wardrobe** to open the same kind of pop-up, showing
     which outfit is selected for that character in this clip (check mark), or none.
     Choose a thumbnail and **Apply**. **No outfit selected is fine**: the character
     then wears their default Cantina look.
- **Making a new location or outfit:** in the toolbar's Add location / Add wardrobe
  panel, the box at the bottom ("Describe a new location…" / "Describe a new
  wardrobe…"): click it, type the creation prompt, and click the round **send arrow**
  at its bottom right.

**How to set up each location** (locations switch on only; repeat for every row of
the Locations table):

1. Toolbar **Locations** → check the cards: if one already matches this location,
   skip it.
2. **Add new location** → type the location name (or a key word like "Westbrook" or
   "cafeteria") in **Search your locations**. If a library card clearly matches the
   sheet's description, click it to add it.
3. Only if nothing matches: click **Describe a new location…**, type the location's
   creation prompt from the sheet exactly, and click the send arrow. Wait for it to
   appear.
4. Click **Done**, then check the location now shows in the Locations panel, and
   record it in `library/locations.csv` (step 3c.3).

**How to set up each outfit:** the same, with the toolbar **Wardrobe** button,
**Add new wardrobe**, **Search your wardrobes** (search the character's name, then
the main garment) and **Describe a new wardrobe…**, typing the outfit's creation
prompt from the sheet. It starts with the character's display name ("Tyrone's
outfit: …") so the card's name says whose it is. Record it in `library/wardrobe.csv`. Since card names repeat, match outfits by the character's name
**and** the picture, never by name alone.

**Outfit behavior (learned Dec 2026):**

- A new description sent in **Describe a new wardrobe…** opens a "Name this wardrobe"
  screen: give the name and Save. The outfit is in the video about 30 s later. Creating
  locations and outfits is **free** (confirmed by the user).
- A new clip **carries over** each character's last outfit (and the Location label), so
  a "none" scene needs nothing selected.
- Clicking a wardrobe card in the "New clip" panel inserts an outfit chip at the cursor.
  **Click it right after that character's chip** (type the `@handle`, Enter, click the
  card, then go on typing), so it attaches to the right character. A card selected
  anywhere else can land on another character.
- Applying an outfit in a clip's **Visuals** edits whoever is visible in the opening
  frame, even if the row belongs to someone else, and can spoil the frame. If a clip
  comes out wrong that way, delete the clip (**...** on the preview → Delete clip) and
  make it again, rather than repairing it.

**4. For each scene from Scene 2 on, in order:**

1. Click the + button.
2. Wait for the prompt box (re-check up to ~10 s with `find`/screenshot).
2b. **Change only what the scene map's Change column says.** If it says "none", select
   nothing and go on. Otherwise, in the New clip panel: for "Location → Lx" (locations
   switch on only), click that location's card under **Locations**; for
   "<character> → Wx" (wardrobe switch on), scroll to **Wardrobes** and click that outfit's card (match by the character's
   name and the picture). A change back to "default" is done after the clip is made,
   in step 6. Take a screenshot and check the selection. If a card is missing from the
   choices, stop and ask (step 3c should have made it).
3. Put the scene's prompt text in, exactly as in its code block (no label, no counts
   line): `form_input` on the box; if the box stays empty or the create button stays
   disabled, click the box and use `computer` `type` instead. Take a screenshot and
   check the full text is there, including the end of it.
4. Click the create button.
5. Wait until the + button is visible and clickable again (check every few seconds
   with `find` or a screenshot, up to ~3 minutes). If a new scene appears in the
   scene list, count it.
6. **Check the clip's wardrobe (and location).** Click the new clip in the timeline →
   **Visuals**. With the locations switch on, the **Location** row must show the
   scene map's location for this scene (the same as the scene before when Change is
   "none"); with it off, leave the Location row alone. With the wardrobe
   switch on, click each character's name under **Wardrobe**: the checked outfit
   must match the scene map, and a "default" character must have **no** outfit
   checked (if Cantina carried one over, try clicking the checked thumbnail to clear
   it, then **Apply**; if it won't clear, stop and ask). If anything is wrong: click the
   right thumbnail under **In this project** (check mark moves to it), **Apply**, and
   look again. Never change a location or outfit the scene map doesn't call for.
   Close the panel (×) before clicking + for the next scene.
7. Report in one short line: "Scene N created — <location>, <outfit changes or
   'no changes'>."

**5. Stop and ask** (don't guess) if any of these happens: an error or warning in
Cantina (content flag, character not found, over a limit), a login page, a credits or
payment prompt, a confirm dialog, the + button not coming back in time, or the page
looking different from what step 3 found. Say which scene it stopped on so the user
can fix it and say "continue", which resumes at that scene. Never click anything about
buying credits, plans or payment, and never accept terms for the user.

**6. Finish** with a list: locations and outfits set up, scenes created (each with
its location and outfits), any scene skipped or failed and why, and a
reminder to check each scene in Cantina's Script view before generating the video.
