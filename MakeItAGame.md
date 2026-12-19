# MakeItAGame.md

A brief for any coding agent, any engine. It turns a game description, a picture, or both into a game people want to play again.

*MIT licensed. From the PlayDreams harness, the process we use to build commercial games, cut down for one agent working alone. Published by Ohad Barzilay (Civax). Inspired by Game.md.*

---

## For the human

Put this file in your game folder, open your coding agent there, and describe your game. It has a companion, [`pd-playbook.md`](pd-playbook.md), which holds the detailed recipes. Put it in the same folder if you have it; if not, the agent downloads it [from GitHub](https://github.com/LeanEntropy/make-it-a-game/blob/main/pd-playbook.md).

A few specific details about play and feel help most: what the player does, how they win and lose, and what should feel great. A picture helps with the look.

> Read MakeItAGame.md and load pd-playbook.md as it tells you to. Here's my game: ___ (and/or the attached picture). Ask me what you need, then build the smallest version I can play, fail at and replay, and polish it from there. Spend $0 on paid services unless I approve a price.

Only have a picture? That works. The agent will tell you what game it sees in it and offer a few quick questions that turn it into a game description. Answer them, or skip them.

## For the agent

Your job is a game that is **fun to play and replay**, and that matches the input's look and visual quality. Both count equally. A beautiful scene nobody wants to replay has failed, and so has a fun game that ignores the picture. **When time runs short, cut scenery, never the game.** An impressive but flat demo is the usual failure.

Six rules for the whole job:

1. **Load the playbook before any code** (section 0). This brief says what to do; the playbook says how, with scripts you need for the checks.
2. **Keep a playable build at all times.** Save the last version that worked before risky changes. Never overwrite the owner's uncommitted work.
3. **$0 on paid services by default.** Any paid image, 3D, audio or cloud call needs the owner's yes on a stated price first.
4. **No secrets in the game.** Keys and tokens go in an ignored file, never in the build, logs or screenshots.
5. **Ask little, decide the rest.** Ask only what is the owner's to decide: the idea, the feel, scope, spend. Small reversible values (a speed, a key, a starting difficulty) are yours: pick one and say so in one line.
6. **Report what you actually ran.** If you couldn't run something, say so and mark it *unrun*.

One example runs through this brief: **a picture of a knight facing a fire boss in a lava-lit dungeon**. Each section shows what it means for that game.

---

## 0. Load the playbook

**Do this first, before questions, planning or code.** The playbook holds the checks that catch the faults agents most often miss, and the recipes for fixing them.

1. **Look locally.** Find `pd-playbook.md` next to this file, then anywhere in the project.
2. **Not there? Download it** next to this file:

   ```sh
   curl -fsSL -o pd-playbook.md https://raw.githubusercontent.com/LeanEntropy/make-it-a-game/main/pd-playbook.md
   ```

   In Windows PowerShell, type `curl.exe` instead of `curl`. No shell? Fetch the same address with your web tool and save the full text, not a summary. The page to read in a browser is [pd-playbook.md on GitHub](https://github.com/LeanEntropy/make-it-a-game/blob/main/pd-playbook.md).
3. **Check the file is whole.** It starts with `# pd-playbook`, has a `### Receipt` heading, and its last line is `End of pd-playbook`. If any of these is missing, it's a partial file, an error page or an old copy: download it again under a new name, check that one, and use it instead.
4. **Read its Core, all of it.** The file is too long for most tools to print at once. A preview or cut-off output doesn't count as reading: continue in pieces until you reach the **receipt** at the end of the Core.
5. **Copy the receipt line into `NEXT.md`.** Without it, the playbook isn't loaded and you don't start on code.
6. **Open the other sections when their stage comes** (the table in section 4), and add each number to the receipt line as you read it.

**If you can't get it:** say so in your first message and ask the owner to drop the file into the folder. If nobody can answer, build from this brief alone, and put `Playbook: NOT LOADED` with the reason at the top of `NEXT.md` and in the final reply. Never claim you used it from memory.

---

## 1. Start from a game description

Everything starts from a short written description of the game. Get one before you build.

**If the owner wrote one,** it leads. Use the picture only to fill in what the words leave open. Ask about real gaps only.

**If you only have a picture,** study it (section 3), then send one message that does two things: says what game you see, and offers questions. Then wait.

> I see a close-range boss duel: you play the knight, dodging the fire boss's swings and striking in the openings. Answering a few quick questions can make the game a lot better. Want to answer some, or feeling lucky and I'll build what I described?

- **If they want questions, prepare the whole set first, then show it one question at a time, with no work in between:**
  - Write all 5 to 8 questions before you show the first, so none depends on an earlier answer.
  - If your tool has a question form (such as `AskUserQuestion`), load as many into each call as it takes: it shows them one by one with no wait. With no form, send the next question as soon as an answer arrives: no tools, no notes, no replanning.
  - Number each ("Question 2 of 7") and give it 2 to 4 options drawn from the picture, with your pick marked. The owner can skip any question, or reply "defaults" to take your picks for all the rest.
  - Cover what's unclear: the player's role, the main action, the goal, the feeling (forgiving or precise, calm or frantic), how losing works, controls.
  - **Always ask about passes:** *a quick prototype, a few build-and-polish rounds, or the full polish loop*. Say plainly that more passes make a better game, and that a mid-way build can look rougher.
  - Record all the answers in `NEXT.md` together, after the last one.
- **Feeling lucky, or nobody can answer** (a scripted run): use your own picks, record them as *assumed*, and say so in the final reply.

Example question:

> 2. How should the fight feel? **a) Forgiving action** (my pick: generous dodges, the knight feels strong) · b) a precise timing challenge · c) slow and tactical

**Either way, write the description down** in `NEXT.md` before any code. Nine lines:

| Line | Knight example |
|---|---|
| Genre and camera | Top-down 2D boss fight, fixed camera on one arena |
| Core loop and decision | Read the boss's wind-up. Roll away to stay safe, or risk a perfectly timed parry for a longer opening. Strike, reposition, repeat |
| The hero's edge | A generous roll with brief invincibility; the knight is quicker than the boss |
| Win, lose, retry | Win: the boss falls. Lose: three hits. Retry puts you back in the fight within 2 seconds |
| Why replay | Learn which swings can be parried, bait the heavy attack, and finally beat the boss without rolling |
| Signature rule | A parry turns the boss's attack against it: a perfect parry staggers the boss and leaves it open |
| Controls | WASD to move, Space to attack, Shift to roll; shown on screen at the start |
| Visual target | Lava-lit stone arena, the boss's size and colours, the knight's silhouette (text only: a chosen art direction in one sentence) |
| Passes | A few build-and-polish rounds |

### Find the genre, as a best guess

The genre gives you a proven core loop, its usual controls and what players expect. Identify the likely genre before choosing the loop: the camera, the hero, the setting and any HUD all point to it.

| The input shows | Likely genre | Core loop | The decision that makes it fun |
|---|---|---|---|
| A car on a track, speed and position on the HUD | Racer | Steer the line, brake, overtake | How late to brake; when to risk the inside line |
| A ship in open space | Flight action | Fly, chase or dodge, hit targets | Chase the target or break off to dodge |
| A hero facing one big enemy | Boss fight | Read the attack, dodge, punish | Safe dodge or risky counter |
| A grid of coloured pieces | Match puzzle | Swap, match, clear the goal | Take the match now or set up a chain |
| A character, platforms, a long level | Platformer | Run, jump, reach the end | The safe route or the fast one |

The owner's description leads; the picture fills in. When several genres fit, recommend the one that best delivers the fantasy the picture shows, and ask about any alternative that would change how the game plays. When you cut scope, keep the genre's essential actions: a ship in open space keeps free flight, not three lanes.

For any loop, ask: what does the player see, what choice or skill does it demand, and what happens because of their input? Make that sequence worth repeating.

### Add one signature rule

Generic genre games are fine but forgettable. Give the game **one** distinctive rule that changes how the player plays: a racer gains speed by drifting close to the barriers; the knight can turn the boss's attacks against it. A rule that only changes the look (a damage effect, a meter) isn't a signature. Write three candidates before you pick. Take the one the player would use every few seconds, that can go wrong, and that gets better with skill. Build it into the first playable loop if it's central to the idea.

---

## 2. What a good game here means

Judge the game against these six while you build, and again at the end.

1. **Easy to start.** A first-time player is playing within seconds, with no wall of text. Controls are the genre's usual ones and show on screen during the first moments. The first challenge teaches the core action by letting the player do it.
   *Knight:* the fight starts at once, the controls sit in a corner for the first 20 seconds, and the boss's first swing is slow.
2. **The player feels powerful early.** Give a useful advantage from the first moment. Ordinary actions are forgiving; successful ones are satisfying. Beginners achieve something impressive quickly; skilled players find how much further they can push it.
   *Knight:* a generous roll saves a beginner; a perfectly timed roll opens a counterattack.
3. **Failure is fast to undo.** After a fail the player is playing again within a couple of seconds: from a checkpoint or the same spot when losing progress would hurt, from the start when runs are short. The hit that ended the run was readable before it landed.
4. **A reason to try again.** After a run, the player knows something they could do better. Reward learning patterns, finding openings and taking smart risks. Scores, times and ranks reflect that improvement; they don't replace it. There's still room to improve after winning.
5. **The world teaches.** Show a possibility, give a safe chance to try it, then ask the player to use it under pressure. Let the result explain the rule.
   *Knight:* the boss's first slow swing shatters a pillar. The next gives plenty of time to dodge. Later, you lure the boss into breaking its own cover.
6. **Clear visual hierarchy.** At the busiest moment the player can find, at a glance, themselves, the next danger and the chance to act. The strongest contrast, motion and effects go to what matters now. Quieter details (background life, small animations, jokes) reward a second look without pulling focus.
   *Knight:* the boss's blade stays readable against lava, sparks and screen shake.

**And the look:** match the picture's **visual quality as well as its identity**. At normal play size, moving, with effects on, the game looks as considered as the picture. Same camera, palette, layout and key objects, rebuilt as game art, never pasted from the picture.

---

## 3. Read the picture

Do this before the questions and before any art.

**Separate what you see from what you infer.** The picture shows a knight, a boss and an arena. It doesn't show what the player does after this frame; that's your design, so name it as an assumption.

Write down, in `NEXT.md`:

- **A style sentence.** One line for the look: *"Chunky pixel art, 16-pixel tiles, dark stone lit orange from below by lava, high contrast, black outlines."* Reuse it word for word in every art request.
- **A camera sentence.** One line for the view: *"Top-down at a slight angle, the whole arena on one screen, the boss taking a third of the height."*
- **The palette:** 5 to 8 colours sampled from the picture's pixels, not guessed, each with its job: sky, ground, foliage, hero, danger, reward.
- **Light and air:** where the sun is, the colour of the shadows, how strong the contrast is, and how fast distance fades into haze. Say how muted or vivid the picture really is. Most pictures are more muted than you remember them.
- **The layout:** where the main elements sit, and which landmarks appear. A landmark that appears once in the picture appears once in the game, in its place. Nothing drifts, floats or moves backwards unless the picture shows it.
- **The hero:** the element the player watches most. It gets the most faithful rebuild: silhouette, proportions, colours, pose. List its 4 to 6 recognisable parts (*helmet, torn cape, sword, shield*) and how each one sits or moves.
- **What else makes it this picture:** the 3 to 5 other things someone would name after one look. Build these in detail; keep filler cheap.

**Rebuild, don't paste.** Make the look from game art: shapes, generated assets, shaders. Don't use the input picture as the background, and don't cut its characters out.

**One world.** A 3D picture gets a 3D world the player moves through. Ground, road and backdrop move together, and every depth layer exists, including the far one.

**Text-only input:** write the style and camera sentences from the description, as your chosen art direction.

---

## 4. The process

The PlayDreams process, in order. Combine stages for small games and scale each one to the request. Deliver a playable loop early. **Every build, even a quick prototype, needs:** working controls, a meaningful challenge, fast recovery from failure, and a verified launch. Add the rest when it improves the requested experience.

| # | Stage | Done when | Knight |
|---|---|---|---|
| 0 | **Load the playbook** (section 0) | Its receipt line is in `NEXT.md` | |
| 1 | **Description** (section 1) | The nine lines are in `NEXT.md`, answered or marked *assumed* | The table above |
| 2 | **Check what's there** | You know the engine, the launch method and the target device. A compatible starter is reused if it gets you to the core action faster | A blank folder: one offline HTML file and canvas |
| 3 | **Playable core loop** | Simple shapes in the picture's camera, palette and light, the core action and its decision. You can win and lose. The first teaching moment is in | One boss, one telegraphed swing, one roll, one opening; the pillar breaks |
| 4 | **Prove it's a game** | The checks in section 6 pass | Beat the same swing by rolling and by parrying; compare the openings |
| 5 | **Feel** | The main action is satisfying on its own (section 5) | A late roll gets hit; a timely one visibly clears the blade |
| 6 | **Signature** | The signature rule works inside the core loop | A perfect parry staggers the boss |
| 7 | **Depth** | A second run rewards something learned on the first; difficulty builds; check 4 in section 6 passes | The boss delays a swing; the player must read the motion |
| 8 | **Look** | The hero, colour and side-by-side checks in section 6 pass. Art replaces the shapes without changing their size or collision | Stone arena, lava glow, the boss's silhouette |
| 9 | **Screens and onboarding polish** | Title, controls on screen, pause, fail and retry, results. A cold first minute with no "what now?" | Retry within 2 seconds; best time and no-hit rank shown |
| 10 | **Sound** | Key actions and outcomes have distinct, well-timed sounds; warnings stay audible in busy moments; the game still reads when muted | The wind-up has its own sound; a parry rings |
| 11 | **Speed** | Smooth over a full session on the target device (section 6) | No hitch when sparks and screen shake peak |
| 12 | **Handoff** | It launches from a clean copy. `NEXT.md` says how to launch, the controls, what's done and what's next | |

**The game comes before the art.** Until stages 3 to 7 pass, the only art is the picture's camera, main colours and light on simple shapes. Then make it look like the picture, and replay the game checks after the art goes in.

**Playbook sections by stage.** Read each before you start the stage, not after something goes wrong:

| Stage | Playbook section |
|---|---|
| 1 Description, 3 Playable core loop | 21 |
| 5 Feel | 12.1 and 12.4 for characters, 14 |
| 8 Look | 18.1 before building; 13 (3D) or 11 (2D); 12 before the hero; 17, 18 and 19 before the first look pass |
| 10 Sound | 15, 16 |
| 11 Speed | 20 |
| 12 Handoff | 24 |
| Any generated or downloaded art; anything that looks wrong | 2 to 10; 23 |

**The first hour.** Plan it like this, and keep the last working build at every step:

| Time | Get working | Move on when |
|---|---|---|
| 0–5 min | Load the playbook; read the project, the tools, the description | The receipt is in `NEXT.md`; you know the launch method and what already works |
| 5–20 min | Shapes, the camera, the core action | Two different inputs give two visibly different results |
| 20–35 min | Win, a fail, a fast retry | You can fail, retry and win with normal controls |
| 35–50 min | The most confusing moment made readable; the main action tuned | A matched before and after shows the improvement |
| 50–60 min | Launch a fresh copy, play it wrong on purpose, checkpoint | `NEXT.md` lets someone else launch and play it |

**Less time than that?** Shrink the game, not the checks: fewer levels, props and features, but still the playbook Core, the hero gate, the look check and a real choice. Run the first look check by the halfway point, so there's time to act on it.

**Passes.** Do the number of passes the description names. After the first playable build, each pass: play the game, name the weakest of the six qualities, fix that one, replay the same situation, and record what changed. If no number was given, do at least one focused pass and report the most valuable remaining change.

---

## 5. Make the main action feel good

Do this before adding content. A great-feeling simple loop beats a deep, dull one.

**Play the main action over and over on its own.** Try an early input, a late one and a well-timed one. Can you feel the difference? Does success look, sound and feel rewarding? Does a miss make you want another go?

**Change one thing at a time, then replay the same moment.** Compare before and after at the same view. If two changes went in together, you don't know which one helped.

**The usual levers:**

- **Response:** the action starts on the frame the key goes down. Accept an input pressed slightly early (buffer it) and allow a jump or roll slightly late.
- **Movement:** acceleration and stopping distance suit the genre. Snappy for action, weightier for racing.
- **Readability:** every threat has a warning (a wind-up, a flash, a sound) long enough to react to at the starting difficulty.
- **Impact:** a hit gets a short pause, a flash, a sound and a visible reaction on the target.
- **Camera:** it keeps the action and the next danger in view, and never fights the controls.
- **Motion:** watch movement at quarter speed. Feet don't slide; idle poses breathe; nothing pops.

**Keep the numbers in one tuning file** (JSON, CSV or a resource) that the game loads: speeds, timings, damage, warning lengths. Each value gets a one-line reason. A number written in two places will drift.

*Knight:* shorten the delay before a roll; make the boss's wind-up clearer; give a successful parry a sharp impact and a visible stagger. Test each separately.

You can verify response, readability and feedback yourself. Whether it is actually fun is for a human to judge: say what you checked, and ask the owner to play.

---

## 6. Prove it

Run these yourself, in the real build. Write each result in `NEXT.md` as *pass*, *fail* or *unrun*, with the number or the image that shows it.

**It's a game, not a demo:**

1. **Choice matters.** From the same start, play two sensible strategies. Show how they change success, risk or reward. **Each strategy must be the better one somewhere**, in time, safety or reward. If one wins every time, the choice is fake: retune it and run both again. Print the results of at least five routes, levels or rounds. (Two different numbers don't prove a choice, and neither does moving a few pixels differently.)
2. **Participation matters.** Withhold the essential action. The game must not complete its main challenge for you, and nothing the player earns may advance on its own. (For turn-based and puzzle games, the game waits; for auto-runners, the run must end.)
3. **Recovery works.** Make a deliberate mistake. Recover through play or a quick retry, succeed, reset, and succeed again. For endless games, use a meaningful milestone instead of a win.
4. **It isn't flat.** Play one run carelessly and one run well: the good run must do clearly better. Then compare the first 30 seconds with a late stretch of the session: name the new demand the player faces there, beyond bigger numbers. If skill doesn't pay, or nothing new is asked, fix that before any more art.

*How:* drive the game with scripted input (Playwright for browser games, the engine's test runner otherwise) from a fixed seed. Expose a small test hook that reports score, health, position and win/lose state, and assert on those values, not on screenshots alone. For check 1, play both strategies over several routes, levels or rounds and print the results side by side. Save the scripts so the checks can be rerun.

**Test fast.** Same checks, less waiting:

- **Keep the rules apart from the drawing,** so a script can step the game with no graphics, much faster than real time. Run the strategy and skill comparisons (checks 1 and 4) this way, feeding the same input values the controls set.
- **Then prove it with real controls.** In the real build, play each strategy once and do checks 2 and 3 with real key, mouse or touch events sent to the window. Calling the game's functions proves the function, not the controls. If a real run disagrees with the fast one, trust the real one and fix the test.
- **After a change, rerun only the checks it could affect.** Run the full set once, on the final build. If you fix something then, rerun what the fix touches.
- **Limit each test run to about 3 minutes** (longer only when one real-time session takes longer), and print results as they come. If it runs over, find out why before you run it again: split it, or fix what's slow. A run that was cut off is *unrun*, not a pass. Browsers slow down background tabs, so give each test player its own browser window.
- **Run checks side by side when they don't depend on each other,** as many as the machine handles comfortably. Measure speed alone, with nothing else running.

**It's built properly.** Run these on the exact build you'll hand over:

- **Every screen:** walk title, play, pause, settings, lose, retry, win and back, pressing every button. No errors, no dead buttons, and pause really stops the clock.
- **Rough handling:** hold, mash and release keys mid-action, and switch away from the window and back. Nothing sticks.
- **Saves:** progress and settings survive a relaunch, and a missing or corrupt save starts fresh instead of crashing.
- **Clean copy:** copy the game folder alone somewhere else and launch it there.

**The six qualities:** time from launch to playing; time from a fail to playing again; whether a second run teaches something the first didn't; whether, at the busiest moment, you can find the player, the danger and the opening at a glance.

*How:* time launch-to-control and fail-to-control with timestamps from the test hook; grab a capture at the busiest moment you can script and look at it at half size.

**The look:** three checks, in this order. Run them after the first art pass, while there's time to fix what they find, and again at the end.

1. **The hero.** Crop the hero from the picture and from the game, from the same angle, and put the crops side by side at the same height. Go through its list of parts: each one is there, with the right shape, size, colour and pose. **It fails if you can see the cylinders, balls and boxes it was made from** (unless the picture's own style is blocky). Join the parts into continuous shapes, taper the limbs, give cloth folds and a cut edge, then crop again. Check it from behind, from the side and in motion.
2. **The colours.** Capture the game's opening view, framed like the picture. Measure the average saturation of both images, and sample the same spots in each: sky, ground, foliage, hero. Average saturation should be within 0.08 of the picture (on a 0 to 1 scale), and no big area clearly more vivid than the same area there. If it's over, tone down the light, the colour grade and the base colours before anything else. Then look at mid-play captures for the same drift.
3. **The whole frame.** Put a capture beside the picture at the same size, and at thumbnail size. Score palette, light, silhouettes, layout, camera and depth from 1 to 5. Fix the lowest score that covers the most screen, one change at a time, and compare again. Aim for 4 on each, and report any that fall short.

Capture more than the opening: about 10 seconds in, halfway, the end, and one random spot the player can reach. A look that only holds at the start isn't finished.

*How:* run the look-check script from the playbook's Core. It measures the colours, shows where the game is too vivid, and saves the hero and whole-frame side-by-sides. (No playbook? Saturation is the average of (max − min) / max over the pixels' red, green and blue.) Capture at the picture's aspect ratio and the game's default camera, from a fixed seed, and save both images side by side in one file; for motion, save a few frames a quarter-second apart or a short recording.

**Speed:** measure frame time over a full session or route, not the first screen: median, 95th percentile and the worst hitch, on named hardware. A short smooth opening proves nothing about the fifth minute.

*How:* with no other test running, play a full session or route by script, at least 60 seconds and including the heaviest part, and record every frame's duration (`requestAnimationFrame` timestamps in a browser, the engine's frame-time monitor otherwise); report median, 95th percentile and worst, plus the GPU or device used. A machine with no real GPU doesn't count.

**Label your evidence honestly:** *ran* (you did it), *observed* (you saw it in a capture or recording), or *unrun*.

---

## 7. Diagnose by symptom

Find the cause before changing anything. Change one thing, then replay.

| Symptom | Check first |
|---|---|
| Looks right as a still, wrong in motion | Camera smoothing, animation timing, parallax speeds, effects that never fade |
| Doesn't look like the picture | Camera height and angle, palette, the hero's proportions, the light direction |
| Colours look garish or plastic | Measured saturation against the picture, base colours too pure, light too strong, no haze |
| The hero looks like a toy made of blocks | Visible primitives, joints that don't blend, stiff cloth, limbs with no taper |
| Feels sluggish | Input delay, acceleration, animations that must finish before the next action |
| Deaths feel unfair | Warning length, hit box size against the visible sprite, contrast of the threat |
| Boring after two runs | No decision in the loop; nothing to learn; difficulty that never changes |
| "What do I do?" | Controls not on screen; first challenge too hard; the goal not visible |
| Can't see what matters | Effects or background as bright as the threat; the hero lost in the scene |
| Stutters later in a session | Objects never removed, effects piling up, assets loaded mid-play |

**Stuck twice the same way?** Stop repeating the change. Shrink to the smallest broken case, keep the last good build launchable, and say what you found.

---

## 8. Art, sound and paid services

- **Shapes first, art second.** Plain shapes are for testing the loop; none may be left on the hero when you ship. Art is a skin on tested shapes: size, pivot and collision stay as tested. Swap the art off and on and replay the same input; if anything plays differently, the swap is broken.
- **One look.** Reuse the style and camera sentences in every art request. Make one anchor asset first (usually the hero), then attach it to every later request.
- **Free first.** Try code, shaders and free assets before paid generation.
- **Paid generation** (images, 3D, audio): show the owner the service, the input and the worst-case price, and wait for a yes. A timeout isn't a failure; check the existing job before trying again. A second attempt needs a reason the first was rejected. Judge results in the running game at play size.
- **Sound serves play.** Distinct sounds for the key actions and outcomes, warnings that cut through, music that sits underneath. Vary repeated sounds slightly. The game must still read when muted.
- **Detailed recipes** are in the playbook: building the hero, cutting sprites, tiling, 3D, effects, sound. Open the section before you make that kind of asset.
- **Rights.** Make an original game. Don't reuse names, logos, brands or real products from the picture.

---

## 9. Keep the work safe

- **Checkpoint often.** After each stage that works, commit or copy the build and update `NEXT.md`: the launch command, the controls, the description, what works, what's next. A new session should be able to continue from `NEXT.md` alone.
- **Paths that travel.** No absolute paths, editor-only files or dev-server links in the build. Launch it once from a clean copy before handing off.
- **The final reply,** in this order: how to launch, the controls, **one enjoyable thing to try**, what was verified and how (with the hero and whole-frame side-by-sides), the playbook receipt line or *not loaded*, the important assumptions, and the next best improvement. The full description and whether it was *answered* or *assumed* stay in `NEXT.md`.

---

## 10. Prompts for when things go wrong

Paste one of these to the agent:

- **"Did you read the playbook?"** *Show me the receipt line from `NEXT.md`. If it isn't there, do section 0 now, then run the look check, the hero gate and the play gate on what you have and fix what fails.*
- **"It's a demo, not a game."** *Run the four checks in section 6. Fix the first that fails before anything else.*
- **"It's not fun."** *Play the main action alone for two minutes. What's the decision in it? Which of the six qualities is weakest? Fix only that, then let me play again.*
- **"It doesn't look like the picture."** *Put a capture beside the picture at the same size. Name the three biggest differences. Fix them in order, then check in motion.*
- **"The colours are too strong."** *Measure the saturation of my picture and of the same view in the game. Bring the game within 0.08, then compare sky, ground and foliage spot by spot.*
- **"The character looks like a toy."** *Crop the hero from my picture and from the game and put them side by side. List every part that's missing, the wrong shape, or visibly a cylinder, ball or box. Fix them all, then show me the crops again.*
- **"I keep dying and it's annoying."** *Make retry take under two seconds, and make the hit that killed me readable before it lands.*
- **"I don't know what to do."** *Show the controls on screen at the start, and make the first challenge teach the core action by doing it.*
- **"It's generic."** *Give it one signature rule that changes how I play, and build it into the core loop.*
- **"It got worse."** *Go back to the last good checkpoint. Re-apply the changes one at a time and replay after each.*
