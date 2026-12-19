# pd-playbook

How to make a game look, sound and run like the owner's picture, and how to check it with code. It is the required companion to [MakeItAGame.md](MakeItAGame.md) ([on GitHub](https://github.com/LeanEntropy/make-it-a-game/blob/main/MakeItAGame.md)), which sets the process, the $0 default and the proof checks. Where the two differ, the brief wins.

**Contents:** [Core](#core-read-all-of-this-before-any-code) · [0 How to work](#0-how-to-work) · [1 Plan the whole game](#1-plan-the-whole-game) · [2 The paid route: offer it once](#2-the-paid-route-offer-it-once) · [3 Lock the look](#3-lock-the-look) · [4 Prompting moves](#4-prompting-moves) · [5 Lettering, logo and icon](#5-lettering-logo-and-icon) · [6 Places from the running game](#6-places-from-the-running-game) · [7 Cutting: key colours and alpha](#7-cutting-key-colours-and-alpha) · [8 Sheets that code cuts apart](#8-sheets-that-code-cuts-apart) · [9 Contact sheets](#9-contact-sheets) · [10 Surfaces](#10-surfaces) · [11 2D sizing, pixel art and animation](#11-2d-sizing-pixel-art-and-animation) · [12 The hero character](#12-the-hero-character) · [13 3D kit built by script](#13-3d-kit-built-by-script) · [14 FX](#14-fx) · [15 Sound effects](#15-sound-effects) · [16 Music](#16-music) · [17 The capture harness](#17-the-capture-harness) · [18 Matching the picture](#18-matching-the-picture) · [19 Judging a capture](#19-judging-a-capture) · [20 Frame time](#20-frame-time) · [21 Design skeleton and the first 30 seconds](#21-design-skeleton-and-the-first-30-seconds) · [22 Spend, jobs and stop rules](#22-spend-jobs-and-stop-rules) · [23 Trouble table](#23-trouble-table) · [24 Before you ship](#24-before-you-ship)

*MIT licensed. Based on the PlayDreams harness and in part on advice from* Making games with fal: a playbook for agents, *. Published by Civax.*

---

## Core: read all of this before any code

This file is far longer than most tools print in one go. **If your tool shows a preview or cuts the output, you haven't read it.** Read the Core in pieces until you reach its receipt line, then open the other sections one at a time, when their stage comes.

To print one section (here 12), on any system with a POSIX shell:

```sh
awk '/^## [0-9]/{p=0} /^## 12\./{p=1} p' pd-playbook.md
```

Without one, list the headings with their line numbers and read that line range.

### Which section, when

| When | Read |
|---|---|
| Before any code | This Core, then 21 (design skeleton, first 30 seconds) |
| Before building the scene | 18.1 (look record), 13 (building a 3D kit) or 11 (2D sizing) |
| Before the hero | 12 |
| Before the first look pass | 17 (capture harness), 18, 19 |
| Effects, sound, music | 14, 15, 16 |
| When frame time is measured, or is over budget | 20 |
| Using generated or downloaded art | 2 to 10 for the asset kind at hand; 22 before any paid request |
| Something looks or sounds wrong | 23 |
| Before handing over | 24 |

Short on time? The Core, 12, 18.5 and 19.3 matter most. Read those and skip the rest before you skip any of them.

### The play gate: pass this before the art

- **Each strategy wins somewhere.** Play both sides of the main choice over at least five routes, levels or rounds, and print a table of time, safety and reward. If one side wins every row, the choice is fake: retune and run again. "The two results differ" is not a pass. Run these comparisons on the game's rules with no drawing, stepped faster than real time.
- **Skill pays, and the game grows.** A good run clearly beats a careless one, and a late stretch asks something the first 30 seconds didn't. Otherwise it's a flat demo, however good it looks.
- **Real input proves the controls.** In the real build, play each strategy once, plus a fail and a retry, with key, mouse or touch events sent to the window. If that disagrees with the fast runs, trust it and fix the test.
- **Don't wait for nothing.** After a change, rerun only the checks it could affect; run the full set once, on the final build. Stop any test run at about 3 minutes, unless one real-time session takes longer, and find out why it's slow. A run that was cut off is *unrun*. Give each test player its own browser window, because background tabs are slowed down.
- **The whole shell:** every screen and button walked, pause stops the clock, settings and progress survive a relaunch, a corrupt save starts fresh, and a copy of the folder launches somewhere else.
- **A check with nothing to inspect isn't a pass.** Report it as *unrun*.

### The look check: run this script

Save it and run it on the opening view, framed like the picture, after the first art pass and again before you hand over. It prints where the game is more vivid than the picture and saves the side-by-sides. A FAIL is a fix, not a note.

```python
# python look_check.py picture.png capture.png [hero-in-picture hero-in-capture]   hero box: x0,y0,x1,y1 as 0..1
import sys
import numpy as np
from PIL import Image

pic = Image.open(sys.argv[1]).convert("RGB")
cap = Image.open(sys.argv[2]).convert("RGB")
size = (960, round(960 * pic.height / pic.width))

def measure(im):
    a = np.asarray(im.resize(size, Image.BOX)).astype(np.float32) / 255
    hi, lo = a.max(-1), a.min(-1)
    return (hi - lo) / np.maximum(hi, 1e-6), a @ np.array([0.2126, 0.7152, 0.0722], np.float32)

(sp, lp), (sc, lc) = measure(pic), measure(cap)
ok = True
for name, p, c, limit in (("saturation", sp.mean(), sc.mean(), 0.08),
                          ("brightness", lp.mean(), lc.mean(), 0.05),
                          ("contrast", lp.std(), lc.std(), 0.03)):
    good = abs(c - p) <= limit; ok &= bool(good)
    print(f"{'ok  ' if good else 'FAIL'} {name}: picture {p:.2f}, game {c:.2f}, allowed +/-{limit}")

cells = []                                        # where is the game more vivid than the picture?
for r in range(4):
    for k in range(6):
        box = np.s_[r * size[1] // 4:(r + 1) * size[1] // 4, k * 160:(k + 1) * 160]
        cells.append((float(sc[box].mean() - sp[box].mean()), f"row {r + 1} of 4, column {k + 1} of 6"))
for d, where in sorted(cells, reverse=True)[:3]:
    print(f"     most over-vivid: {where}, {d:+.2f}")

def side_by_side(a, b, h, out):
    a, b = (im.resize((round(im.width * h / im.height), h), Image.LANCZOS) for im in (a, b))
    sheet = Image.new("RGB", (a.width + b.width + 8, h), "white")
    sheet.paste(a, (0, 0)); sheet.paste(b, (a.width + 8, 0)); sheet.save(out)

side_by_side(pic, cap, 540, "look-frame.png")
if len(sys.argv) > 4:
    crop = lambda im, s: im.crop([round(float(v) * (im.width, im.height)[i % 2]) for i, v in enumerate(s.split(","))])
    side_by_side(crop(pic, sys.argv[3]), crop(cap, sys.argv[4]), 720, "look-hero.png")
sys.exit(0 if ok else 1)
```

- **Fix saturation first:** sunlight and sky-light strength, then the colour grade (mix each pixel 10 to 20% toward its own grey), then the base colours of the biggest areas. Adding haze with distance also calms a scene.
- **Then open both images and look.** The numbers can't see a wrong shape. `look-hero.png` is what the hero gate below is judged on.
- **Mid-play views** hold different things, so their averages may differ. Compare like with like: sky with sky, foliage with foliage.
- The check can't tell a rebuilt scene from a pasted picture. Pasting the picture is an automatic fail.

### The hero gate

The player looks at the hero for the whole game. Before any other art polish:

1. **List its 4 to 6 recognisable parts** from the picture, with the shape, colour and pose of each.
2. **Pick the route,** best first: the owner's own asset; a paid model, if approved; a free CC0 character with a fitting build, recoloured and given the picture's parts (1.1); a script in Blender, if it's installed; code (12.0).
3. **Crop the hero** from the picture and the game at the same angle and height, side by side, and tick the list.
4. **It fails if you can name the primitive a part was made from,** unless the picture's own style is blocky. Rebuild that part and crop again. Check it from behind, from the side and in motion.

### Automatic fails

Any one rejects the build, whatever else is good:

- The owner's picture, or a cut-out from it, appears in the game.
- The hero shows the primitives it was built from, or can't be read at 1/4 size.
- The opening view's saturation is more than 0.08 above the picture's.
- One strategy always wins, or a careless run does as well as a good one.
- The player, the next danger or the chance to act can't be found at a glance at the busiest moment.
- A missing state: no lose, no results screen, no retry.
- The HUD covers the play area, or text sits over busy art with no plate or outline.
- A visible seam, halo, fringe or stray key-colour pixel at play size; misspelt or garbled lettering.
- An impossible object (six fingers, three wheels, parts that don't connect).
- Errors in the console, or a 95th-percentile frame near 33 ms (20.3).

### Receipt

You have read the Core. Copy this line into `NEXT.md`, then add each section number as you read it:

`Playbook · receipt amber-kestrel · source: <path or URL> · sections read: Core`

---

## 0. How to work

**Every asset is a pipeline: a prompt (or a free source), a model (or code), then a script** that makes the raw material a game asset.

**Eight habits.**

1. **Ask for something code can take apart:** four views on white, sixteen icons on flat magenta, eight footsteps with pauses. One request, many assets.
2. **Code does whatever must be exact:** repeats, normal maps, sizes, skeletons, loop points, loudness, and every number gameplay measures (a door's width, a platform's height).
3. **Attach what exists.** A capture holds the camera and layout steady, the approved hero holds the style, and the draft you picked holds its design while you refine it.
4. **Draw several, keep one, refine that one.** Compare a few directions from the same template side by side, then send the winner back for a clean final version.
5. **Write the intent before you judge** (3.4), and judge against it.
6. **Judge it in the game:** from where the player stands, under the music.
7. **Make every request repeatable.** Prompts live in files, results go to disk at once, scripts skip what already exists.
8. **Hero first, shapes everywhere else.** The hero, the title and the first frame get the most care; everything else is a tidy kit (sections 12, 5, 18.6, 13).

**Also from the brief:** $0 without the owner's yes on a stated price (section 2 is how to ask); art is a swappable layer keeping the placeholder's size, pivot and collision; one-shot runs use the free routes and list paid options as open; the owner's picture is the target. **Numbers are starting values:** tune in the game and record what you settled on.

**Code.** Python 3 with NumPy, Pillow and SciPy (`pip install numpy pillow scipy soundfile`); browser snippets are plain JS. Shared helpers:

```python
import numpy as np
from PIL import Image

def load(path, mode="RGBA"):                     # float32 0..1, as stored (no gamma change)
    return np.asarray(Image.open(path).convert(mode)).astype(np.float32) / 255.0

def save(arr, path, **kw):                       # HxW -> L, HxWx3 -> RGB, HxWx4 -> RGBA
    Image.fromarray((np.clip(arr, 0, 1) * 255 + 0.5).astype(np.uint8)).save(path, **kw)

def smoothstep(e0, e1, x):
    t = np.clip((x - e0) / (e1 - e0), 0.0, 1.0)
    return t * t * (3.0 - 2.0 * t)
```

**Files.** Nothing under `asset-src/` ships.

```text
asset-src/raw/          every raw result, never edited or deleted
asset-src/manifests/    one per asset kind: intent, prompts, settings, chosen candidates
asset-src/records.jsonl one line per asset: source, model, date, licence, parent, verdict
asset-src/review/       captures, contact sheets, 3x3 previews, listening packs
spend.jsonl             every paid request (section 22)
<game>/assets/          finished files only
```

---

## 1. Plan the whole game

1. **Walk one whole session** (title, first input, near miss, loss, win, retry, results) and list every character, object, surface, sign, icon, screen, sound and the music. No lose moment or results screen means a demo.
2. **Sort by recipe** and **split model work from code work:** models give the look; code builds exact sizes, simple geometry and anything gameplay measures. A generated asset fits the placeholder's size and pivot, never the reverse.
3. **Price the paid lines as one package**, offered once (2); on a "no" each line takes its free route.
4. **Order:** anchor → places → hero and cast → surfaces and sheets → title → sound → music, each stage feeding the next, into a greybox at real sizes and camera.

### 1.1 Free sources

| Need | Where to look |
|---|---|
| Characters, props and kits, many already rigged and animated | Kenney, Quaternius (CC0) |
| Textures, skies, models | Poly Haven, ambientCG (CC0) |
| 2D art and sounds | OpenGameArt, Freesound (the licence varies per file) |
| Retro sound effects | sfxr-family generators |

Check the licence on the asset's own page when you download it, and record it (24). A free model still has to pass the hero gate: recolour it, change its proportions and add the picture's parts. Mixed packs need one palette and one light to look like one game.

### 1.2 Worked plan

**A picture of a knight facing a fire boss in a lava-lit dungeon** (the brief's example; top-down 2D, chunky pixel art).

| Need | Section | Count | Paid route | Free route |
|---|---|---|---|---|
| Style, view and camera sentences; look record | 3, 18.1 | 1 each | – | – |
| Anchor: the knight | 3.3, 12 | 3 candidates, pick 1 | image model | owner's picture + best capture |
| Arena concept from the greybox capture | 6 | 2 | image edit | – (build from the look record) |
| Knight parts sheets: front, back, side | 12.5, 8 | 3 sheets of 12 cells | image edit from the anchor | hand-drawn parts in code (shapes + palette) |
| Boss parts sheets | 12.5, 8 | 3 sheets | image edit | same |
| Faces: knight visor states, boss eyes and mouth | 12.4 | 1 sheet 8x4 | image | code-drawn |
| Floor: stone slabs, exact 4x4 | 10.3 | 1 tile + height | image | code-drawn slabs with noise |
| Lava: irregular, scrolling | 10.2, 14 | 1 tile | image | noise shader |
| Wall runs: middle, end, corner, door | 8, 11.1 | 1 sheet of 9 | image | CC0 tileset |
| Pillars: intact, cracked, broken (one common box) | 8.4 | 1 sheet of 3 | image | code-drawn |
| Pickups and HUD icons | 8 | 1 sheet of 12 | image | CC0 icons |
| Title logo with lettering, icon | 5 | 5 directions + refine + icon | image | code-font title over a code-drawn emblem |
| Sparks, embers, fire, smoke, hit flash | 14 | – | – | code |
| Sound effects: steps, roll, swing, hit, parry ring, boss wind-up ×3, boss roar, stagger, fire loop, lava loop, pickup, hurt, death, win sting, lose sting, menu move/confirm, countdown | 15 | ~22 cues, 2–9 prompts each | sound model | synthesised + CC0 |
| Music: fight loop, final-phase loop, menu | 16 | 3 | music model | CC0 / generative |

---

## 2. The paid route: offer it once

Generated art and sound are the biggest lever on matching a picture's quality. The $0 default stands; put one priced choice to the owner **once, as the last question of the first round**, then don't ask again:

> 8. Paid art and sound? I can make the art and sound with generation services for about **$[worst case]** in total (worst case, retries included): [anchor ×3, arena concept ×2, 6 character sheets, 4 item and tile sheets, logo ×5 + icon, ~22 sounds, 3 music loops], through [provider]. **a) Yes, up to $[cap]** · b) Only the hero and the title, about $[smaller] · **c) No, free only** (my pick if you'd rather not spend: code-drawn art, CC0 packs, synthesised sound)

- Price every line from the provider's live price page, times the number of outputs, plus 50% for retries and the probe (22.1). If you can't find a price, leave that line out of the offer.
- A yes sets a batch cap. Your judgement never raises it.
- No answer, or a scripted run: free route, and list the package as an open question in the final reply.

**Proven model families per job.** Names and limits change: read the model's current page before the first call, and send one low-setting probe.

| Job | Model family | Send | Expect back |
|---|---|---|---|
| Concepts, model sheets, item sheets, lettering, logo, edits with references | Gemini-family image (generate + edit) | prompt; reference images as a list; resolution 2K (4K for a model sheet); aspect 16:9, 1:1 or 4:3; PNG; highest thinking level | ~2048² at 2K 1:1; ~2720×1530 at 2K 16:9; ~2336×1752 at 2K 4:3; ~5440×3060 at 4K 16:9 |
| Irregular surfaces, their height maps, wear masks | GPT-image-family (generate + edit) | prompt; square ~1024; quality high; PNG; one image | 1024² |
| Hero body from four views | Multiview-to-3D (e.g. Tripo-family) | views in order front, left, back, right; texture and PBR on, detailed quality; a face cap if offered | GLB, often millions of triangles and 100+ MB: decimate (12.3) |
| One organic prop | Image-to-3D, same families | one clean picture on white; cap the faces; texture on for a finished prop | GLB |
| Sound effects, short musical stings, creature noises | Text-to-sound (e.g. ElevenLabs-family) | text; duration 0.5–22 s; prompt influence 0.5–0.7; loop on for sustained sounds | MP3 |
| Music | Text-to-music, same family | prompt; ~120 s; instrumental forced | MP3 |

**Hosts.** One key at a model marketplace (fal is one; Replicate is another) reaches all of these; each vendor's own API is the alternative. Keys live in an ignored env file, never in the game: a shipped game loads finished files and calls no model.

---

## 3. Lock the look

### 3.1 The style sentence

Rendering style, palette, line, materials. Reuse it **word for word** in every concept, character, prop and sheet request. Rewording it "a bit" is how drift starts.

> Chunky toy-like 3D with flat clean colours, soft rounded bevels, matte materials, palette of warm cream, teal and coral with charcoal shadows; no outlines.

Lead with the palette as named hexes and their roles if the model ignores it.

### 3.2 The view sentence, per asset kind

| Asset kind | Style sentence | View sentence |
|---|---|---|
| Places, scenes, backgrounds | yes | the game's camera |
| Things that stand on the floor, in a game seen at an angle | yes | the camera's angle: "seen from the front and above, about 60° down, lit from the upper left, no shadow on the ground" |
| Icons, decals, signs, UI art | yes | flat and front-on, orthographic |
| Surfaces and materials | no (material words only) | flat top-down, orthographic, shadowless |
| Model sheets for 3D | yes | front, left, back, right, orthographic, one scale |

The engine draws contact shadows; never paint them.

### 3.3 The anchor

One approved image that fixes the style, usually the hero.

- **Owner present:** three candidates on a contact sheet (9); their choice is the anchor.
- **One-shot at $0:** the anchor is the owner's picture plus your best in-engine capture.
- **Pin it:** file name and sha256 in `records.jsonl`. A changed file is no longer the anchor.
- **Never chain from the last output.** Every new asset comes from the anchor or an approved baseline. Output-to-output chaining compounds drift.

### 3.4 Intent per asset

> "Wooden supply crate; sits on the dock floor at 1×1 tile, seen from the game camera; must read as breakable at 48 px; not metal, not glowing."

A reject then has a reason, and the next attempt a changed hypothesis (22.3).

### 3.5 Recurring characters

One approved reference sheet plus two lists. **Must keep:** silhouette, 2–4 palette colours, the defining details (scar, hat brim, number of buttons). **May vary:** pose, expression, outer layer. Make every new view from the approved sheet, tick the must-keep list item by item before accepting, and record rejects so nobody builds from them. If the sheet is replaced, re-derive every view.

**When consistency fails, climb one rung at a time:** baseline + short change prompt → baseline as reference image → a separate style reference → a control image (pose or depth) → a trained model. Record the rung.

---

## 4. Prompting moves

| Move | Do |
|---|---|
| **Say what it's for** | "for 3D modelling", "as a cut-out sprite", "as a seamless floor texture", "as a title logo" |
| **Keep, then change** | With an image attached: say what stays exactly, then name the one change. Anything not named as kept may drift |
| **Label attached images** | "The first image is the character. The second shows the style to match." |
| **Nouns and materials, not moods** | "scuffed olive rubber matting with raised diamond studs", not "a nice gym floor" |
| **Fix the view and the light** | Your view sentence; "soft, even, shadowless light" for anything the engine will light |
| **Fix the background** | Plain white for a mesh source; one flat named key colour for anything code cuts (7); nothing for true transparent output |
| **Quote exact lettering** | Text in quotes, spelled letter by letter, "and no other words" (5) |
| **End with what's absent** | "No text, no logos, no ground shadow, no other characters." Models without a negative prompt respond better to the positive form: "an empty, plain background" |
| **Template with a slot** | One shared paragraph, one line per item |
| **Own words for style** | Name techniques and materials, never another game, film, brand or artist |
| **Full quality for anything code cuts** | PNG, high resolution, highest quality or thinking setting |
| **No quality slop** | Drop "8K", "masterpiece", "ultra-detailed": they push toward a generic look |
| **Another take** | Repeat a prompt line in the manifest to draw the same words again |

**An edit that changes shape was redrawn.** Measure output aspect against input; off by more than 2% means the subject moved. Reject it and restate "keep exactly".

---

## 5. Lettering, logo and icon

Generated lettering is allowed for **titles, logos and in-world signs**, because they are the hero moments of the first frame. It must pass the read-back check. **Code renders** every HUD and UI word, every number, anything dynamic or translated, and any line longer than about four words.

### 5.1 Rules for any lettering request

- Quote the exact text, give it letter by letter ("spelled B-R-A-S-S"), in capitals, and say "nothing else: no other words, no tagline, no numbers, no signature, no watermark".
- Short: a title up to ~20 characters, a sign up to ~4 words.
- Give shapes as proportions: "four times as wide as it is tall".
- Ask for a thick, even outline round the whole mark so its silhouette is one shape and it cuts cleanly.

### 5.2 The read-back check

1. Open the result at 2× zoom. Spell what you see, letter by letter, in your notes **before** looking at the request. Then compare. Any added, missing, doubled or malformed glyph fails it.
2. If OCR is available, run it too; a stylised title may defeat OCR, so a mismatch there means look again, not automatic fail.
3. Check at play size on the contact sheet (9): it must read in one glance at the size the title screen shows it.
4. **Fail twice → fall back:** keep the generated emblem without letters and set the title in code with a commercially licensed font, outline, fill and effects drawn by the engine.

```python
def read_back(path, expected):                       # optional OCR help; your eye decides
    import pytesseract
    norm = lambda s: "".join(c for c in s.upper() if c.isalnum())
    got = norm(pytesseract.image_to_string(Image.open(path).convert("L")))
    return got == norm(expected), got
```

Never slice a raster wordmark into letters to animate them: touching letters tear. Animate the whole mark (scale, shine sweep, outline pulse).

### 5.3 The logo

1. **Five directions from one template** at 16:9.
2. **Compare** on a contact sheet: on dark, on light, over a game capture, and at 1/4 size.
3. **Refine** the chosen one: "Turn this logo into finished title art. Its layout, letter shapes and colours stay exactly as they are; only the edges get cleaner."
4. **Cut** with border-only keying (7.5); run the read-back check on the cut.

> Title logo for a video game called "[NAME]": [the game in one sentence, and its style]. It must look like the finished title art of a released game: custom letterforms with real character, confidently designed.
>
> The only text is "[NAME]", spelled [N-A-M-E], in capital letters. Nothing else: no tagline, subtitle, numbers, signature or watermark.
>
> [Direction: one paragraph of idea.]
>
> Use only these colours: [palette hexes]. A thick, even [dark] outline surrounds the whole logo so its outer silhouette is one compact shape that reads on any background. Inside the outline the finish may be rich ([finish]); nothing goes beyond it: no outer glow, no drop shadow, no loose sparkles, no lens flare. It must not resemble any real brand, team, league or existing game's logo.
>
> Background: one perfectly flat pure magenta (#FF00FF) from edge to edge, no gradient, texture or vignette. The logo sits centred and whole with a wide magenta margin all round. No magenta, pink or purple anywhere in the logo.

### 5.4 Signs

Put signs on an item sheet (8) with each sign's exact words quoted in its line, and add to the style paragraph: "All lettering is sharp and spelled exactly as written here; no other words appear." Run the read-back check per cell. A sign that fails twice becomes a blank sign with code-drawn words on top.

### 5.5 The icon and exports

- Icon: from the logo as reference, at 1:1, plus a flat solid-fill version. Add: "it must read at 32 pixels as one bold, simple shape with no fine detail."
- Store and launcher icons are full-bleed squares: no rounded corners of your own, and opaque where the store asks for it.
- Export by code: logo at 2000 px wide and half; icon 512 and 1024; favicons 32 and 192 from the flat version; touch icon 180 on a solid fill; link-preview card 1200×630.

---

## 6. Places from the running game

1. Capture the running game at the real camera, aspect ratio and sizes (17).
2. Send it as the edit input at 16:9, with the anchor (or the owner's picture) as the second image.
3. Prompt:

> Here is a capture of our game: [what it shows]. Do not move the camera or change the framing. Leave [the layout the gameplay depends on] and [the player character] where and as they are. Every grey block is a stand-in; restyle all the rest as [the place, in a phrase]: [ground, walls, buildings, lighting and atmosphere, as concrete nouns]. Make every structure from a few bold, blocky, sharp-cornered pieces (crates, pillars, girders, panels, tubes, steps), the sort a level designer assembles from primitives, with no intricate sculpting. Keep [the play area] level, uncluttered and readable, with every hazard and goal easy to spot. Match the style of the second image. Add no writing, HUD, logos or extra characters.

For a restyle of a finished level, replace the grey-block sentence with "keep the same [look] as the capture".

4. **Feasibility:** real camera, readable silhouettes, detail falling off with distance, 3–4 depth layers, modest light, few hero objects. Mark it *feasible*, *feasible with a named trick*, or *overreach*. A concept that hides a hazard, a goal or the player is rejected however good it looks.
5. Build the level to match (13 for 3D, 11 for 2D), every gameplay measurement unchanged. Label the picture *concept*, never *in-engine*.
6. Capture from the same camera and lay the two side by side. Because the concept uses your camera, any shape in it can be measured against the build.

---

## 7. Cutting: key colours and alpha

### 7.1 Which route

| Route | Use when | Watch for |
|---|---|---|
| **Native transparency** | The model offers it | Describe no background in the prompt (prompt text outranks the setting). Glass and smoke come back opaque. A "transparent" result with no transparent pixel failed: re-prompt, don't key it |
| **Flat key colour** | Everything else, and any image you didn't generate | Name the key in the prompt (7.2) |
| **Brightness as alpha** | Smoke, steam, glows, sparks (7.6) | A key can't cut a soft edge |

**Native alpha is rarely exactly 255** (one model returned 254 everywhere). Test opacity with `alpha >= 0.98`, never `== 1.0`.

### 7.2 Choose the key

- Magenta `#FF00FF` by default; cyan `#00FFFF` for red or purple subjects; green `#00FF00` only if nothing is green.
- Name the hex and forbid its family inside the subject: "The background is one perfectly flat, uniform, pure magenta (#FF00FF). There is no magenta, pink or purple anywhere inside the items." For cyan: "no cyan, turquoise, teal or blue".
- The keyer must use the colour the prompt named. A mismatch silently removes nothing.

### 7.3 Smooth-step alpha and despill

```python
def key_out(rgb, key="magenta", lo=45/255, hi=120/255, despill_all=False):
    r, g, b = rgb[..., 0], rgb[..., 1], rgb[..., 2]
    if key == "magenta": m, chans = np.minimum(r, b) - g, (0, 2)
    elif key == "cyan":  m, chans = np.minimum(g, b) - r, (1, 2)
    else:                m, chans = g - np.maximum(r, b), (1,)        # green
    alpha = 1.0 - smoothstep(lo, hi, m)        # opaque where m <= lo, clear where m >= hi
    out = rgb.copy()
    where = np.ones_like(alpha, bool) if despill_all else alpha < 1.0
    for c in chans:                            # take the key's tint out of the edges
        out[..., c] = np.where(where, np.clip(out[..., c] - np.clip(m, 0, None), 0, 1), out[..., c])
    return out, alpha
```

Raise `hi` if a halo remains; lower `lo` if the subject's edges are eaten. Despill only partly clear pixels for hard art; everywhere for wispy things like leaves.

### 7.4 Edge spread and premultiplied resizing

Clear pixels still carry colour, and filtering blends it in: a magenta fringe in-game from a cut that looked clean. Give every mostly-clear pixel the nearest solid colour, and resize premultiplied.

```python
from scipy.ndimage import distance_transform_edt

def spread_edges(rgb, alpha, solid_above=0.6):
    solid = alpha > solid_above
    if not solid.any():
        return rgb
    _, (iy, ix) = distance_transform_edt(~solid, return_indices=True)
    return rgb[iy, ix]

def resize_rgba(path, size):
    im = Image.open(path).convert("RGBa").resize(size, Image.LANCZOS).convert("RGBA")
    arr = np.asarray(im).astype(np.float32) / 255.0
    return np.dstack([spread_edges(arr[..., :3], arr[..., 3]), arr[..., 3]])
```

Save PNG, or WebP with `exact=True` (Pillow) so colour under clear pixels survives. **The full cut:** key out → spread edges → trim with 4 px margin → save → check on dark and light (9).

### 7.5 Border-only keying for logos and emblems

Clears only background connected to the border, so key-like colour inside the art survives.

```python
from scipy.ndimage import label, binary_dilation, binary_erosion

def border_key(rgb, key="magenta", min_border=0.98, min_speck=64):
    _, soft = key_out(rgb, key)
    keyish = soft < 0.5
    border = np.concatenate([keyish[0], keyish[-1], keyish[:, 0], keyish[:, -1]])
    if border.mean() < min_border:
        raise SystemExit("border is not the key colour: refuse the image, don't guess")
    lab, _ = label(keyish)
    edge_ids = np.unique(np.concatenate([lab[0], lab[-1], lab[:, 0], lab[:, -1]]))
    art = ~np.isin(lab, edge_ids[edge_ids > 0])
    lab2, _ = label(art)
    art &= np.bincount(lab2.ravel())[lab2] >= min_speck  # drop loose specks
    alpha = art.astype(np.float32)
    band = binary_dilation(art, iterations=2) & ~binary_erosion(art, iterations=2)
    alpha[band] = soft[band]                             # soft edge only along the outline
    rgb2, _ = key_out(rgb, key)
    return np.dstack([spread_edges(rgb2, alpha), alpha])
```

An enclosed hole (inside a ring) stays filled; clear it on purpose if it should be clear.

### 7.6 Brightness as alpha for soft effects

Ask for white (or one light colour) on pure black. Use it additively as is (black adds nothing), or convert for normal blending:

```python
def alpha_from_luma(path, floor=0.02):
    rgb = load(path, "RGB")
    lum = rgb @ np.array([0.2126, 0.7152, 0.0722], np.float32)
    alpha = np.clip((lum - floor) / (1.0 - floor), 0, 1)
    a = np.maximum(alpha[..., None], 1e-3)
    colour = np.where(alpha[..., None] > 1e-3, np.clip(rgb / a, 0, 1), 1.0)   # un-premultiply
    return np.dstack([colour, alpha])
```

Tint in the engine; judge over both dark and light parts of the scene.

---

## 8. Sheets that code cuts apart

The cheapest route to a consistent set of static things (icons, pickups, props, signs, decals, body parts, face cells); in 2D the main pipeline. **A count isn't enough:** one split plus one merge still counts 16, and every later name lands on the wrong picture. Use fixed cells, per-cell checks, fixed slots and an identity review.

### 8.1 The prompt

- State columns and rows; each item sits **whole inside its own cell**, centred, with wide empty gaps.
- A square 2K sheet holds up to 16 (4×4). Use fewer for large, detailed or lettered items. 16, 12, 9, 7 and 4 all work.
- One shared style paragraph, then one numbered line per item, row by row.

> A sheet of [twelve] separate [game pickups], in a neat grid of [four] columns and [three] rows, each item whole and centred inside its own cell with wide, even gaps of plain background around it; no item touches its cell's edges or another item. [Style sentence.] [View sentence.] Drawn as flat artwork ready to cut out: no wall or surface behind it, not a photo or mock-up, no drop shadow, no glare. Soft, even, shadowless light. The background is one solid pure magenta (#FF00FF), completely even, with no grid, labels or numbering on it. There is no magenta, pink or purple inside any item. [No text anywhere. | All lettering is spelled exactly as quoted, with no other words.]
>
> Row 1, left to right: 1. [shape, colours, materials, proportions, any quoted words]. 2. [...]. Row 2, left to right: 5. [...]

### 8.2 Cut by fixed cells, with checks

Key the sheet first (7.3), then:

```python
from scipy.ndimage import label

def cut_grid(rgba, cols, rows, names, gutter=0.04, min_fill=0.01, crumb=0.004):
    """names[row][col]. Every cell keeps its slot id, even when it fails."""
    solid = rgba[..., 3] > 0.5
    H, W = solid.shape
    slots = []
    for r in range(rows):
        for c in range(cols):
            y0, y1 = round(r * H / rows), round((r + 1) * H / rows)
            x0, x1 = round(c * W / cols), round((c + 1) * W / cols)
            cell = solid[y0:y1, x0:x1]
            g = max(2, int(gutter * min(cell.shape)))
            s = {"slot": f"r{r+1}c{c+1}", "name": names[r][c], "status": "ok"}
            lab, n = label(cell)
            sizes = np.bincount(lab.ravel())[1:] if n else np.array([0])
            big = int((sizes >= crumb * sizes.max()).sum()) if n else 0
            if cell.mean() < min_fill:
                s["status"] = "empty"
            elif cell[:g].any() or cell[-g:].any() or cell[:, :g].any() or cell[:, -g:].any():
                s["status"] = "touches-cell-edge"      # clipped, or a neighbour spilling in
            elif big > 1:
                s["status"] = f"pieces:{big}"          # split item or stray part: look at it
            if s["status"] == "ok":
                ys, xs = np.where(cell)
                s["box"] = [x0 + int(xs.min()), y0 + int(ys.min()),
                            x0 + int(xs.max()) + 1, y0 + int(ys.max()) + 1]
            slots.append(s)
    return slots
```

| Check | Catches | Fails at |
|---|---|---|
| Count | Missing or extra items | not an exact match with the manifest |
| Occupancy | Empty cell | under 1% of the cell solid |
| Gutter | Clipped item, or a neighbour crossing in | any solid pixel within 4% of the cell edge |
| Pieces | One item as two, or a stray fragment | more than one piece above 0.4% of the largest (look, don't auto-reject: a lamp and its glow is legitimately two) |

**A failed cell keeps its slot.** `r2c3` stays `r2c3`. Never renumber to close a gap. Regenerate only the failed slots (single-item request with the anchor and a sibling attached), or redo the sheet.

**Free cutter** for sets where names don't matter (leaves, rubble, generic decals): grow the opaque mask by 0.4% of the sheet width (0.6% for wispy things), label connected regions, drop regions under 0.1% of the sheet area, number in reading order.

### 8.3 Identity review

Write each item to its own named PNG (`pickup-health.png`, never `item_07.png`). Build a labelled review sheet (9) at play size. Tick each: *is this the thing the name says?* Only ticked items go into the game. Record the sheet as each item's parent.

### 8.4 One common box for states and frames

States or parts of one thing (door closed, ajar, open; a pillar intact, cracked, broken) are all cropped by **one shared box**: the union of their content boxes measured from each cell's top-left. Same size, same anchor, no jumping.

### 8.5 Atlas

After review, and after checking your engine's import (padding, pivot, mipmaps). Prefer the engine's packer. Otherwise: resize each item by its manifest scale (premultiplied, 7.4); start at the scale where items would cover 62% of a 2048² atlas, sort tallest first, fill rows with 6 px gaps (8 for leaves), and shrink all by 5% until they fit. Spread edge colour over the whole atlas once more. Save WebP quality 92 with `exact=True`. Write each rect as pixels and as 0–1 fractions pulled in by 1.5 px.

A sheet pays only if most cells survive: track cost per accepted item, rejects included.

---

## 9. Contact sheets

Choose at play size on the real backgrounds: halos show on one background only, and fine detail vanishes at play size.

```python
from PIL import Image, ImageDraw, ImageOps

def contact_sheet(paths, play_px, capture=None, out="asset-src/review/contact.png"):
    bgs = [("dark", (24, 24, 28)), ("light", (236, 234, 228))]
    if capture:
        bgs.append(("game", Image.open(capture).convert("RGB")))
    cell, label_h = play_px + 24, 18
    sheet = Image.new("RGB", (cell * len(paths), (cell + label_h) * len(bgs)), (90, 90, 90))
    draw = ImageDraw.Draw(sheet)
    for i, p in enumerate(paths):
        im = Image.open(p).convert("RGBA")
        w, h = im.size
        im.thumbnail((play_px, play_px), Image.LANCZOS)
        for j, (name, bg) in enumerate(bgs):
            x, y = i * cell, j * (cell + label_h)
            tile = Image.new("RGB", (cell, cell), bg) if isinstance(bg, tuple) else ImageOps.fit(bg, (cell, cell))
            tile.paste(im, ((cell - im.width) // 2, (cell - im.height) // 2), im)
            sheet.paste(tile, (x, y))
            draw.text((x + 3, y + cell + 2), f"{p.split('/')[-1]} {w}x{h} on {name}", fill=(255, 255, 255))
    sheet.save(out)
```

- `play_px` is measured from a capture. Add a 2× column for edges, seams and lettering.
- **The contact sheet is for choosing; accepting happens in the game**, in place of the placeholder.
- Show the owner the sheet at every real design choice. Rejects stay in `raw/`, out of the manifest.

---

## 10. Surfaces

### 10.1 Routes

| Route | Use for |
|---|---|
| Finish in code (10.2) | Irregular materials: stone, grass, worn metal, cloth, dirt; fine regular patterns (dozens of small units) |
| Exact-count pattern, resize only (10.3) | Regular patterns with large units: floor tiles, panels, bricks a few to the picture |
| Draw it in code | Checkerboards, stripes, grids |
| The provider's tiling option | Anything, but it's a request, not a guarantee: still run 10.4 |

The colour prompt for an irregular material:

> A tileable surface, shot straight down with an orthographic camera under soft, uniform light that casts no shadows. The material fills the whole frame evenly, with no props, no vanishing lines, no darkened corners and no writing. [The material seen close, in one or two concrete sentences.]

### 10.2 Make it tile: mean-preserving cross-fade, then flatten

Work at 1024² in stored values (no gamma change).

```python
from scipy.ndimage import gaussian_filter

def make_tileable(img, band=0.22):
    """Mix each pixel with the one half a tile away, about the mean, rescaled so the band keeps contrast."""
    for axis in (1, 0):
        n = img.shape[axis]
        i = np.arange(n)
        w = smoothstep(0.0, band, np.minimum(i, n - 1 - i) / n)   # own share: 0 at edge, 1 inside
        shape = [1, 1, 1]; shape[axis] = n
        w = w.reshape(shape)
        mean = img.mean(axis=(0, 1), keepdims=True)
        a, b = img - mean, np.roll(img, n // 2, axis=axis) - mean
        img = (w * a + (1 - w) * b) / np.sqrt(w ** 2 + (1 - w) ** 2) + mean
    return np.clip(img, 0, 1)

def flatten(img, cells=8, amount=0.75):
    """Remove most broad colour variation so no blotch repeats; wraps, so it stays seamless."""
    h, w = img.shape[:2]
    broad = gaussian_filter(img, sigma=(h / cells, w / cells, 0), mode="wrap")
    return np.clip(img - amount * (broad - img.mean(axis=(0, 1), keepdims=True)), 0, 1)
```

Tile the colour, then flatten the colour only. If a wanted feature (a crack, a stain) disappears, lower `amount`.

### 10.3 Regular patterns: exact counts, resize only

A cross-fade doubles joints near the edges. Ask for exact counts with joints on the borders, then only scale:

> Seamless repeating swatch of [the material], viewed straight down through an orthographic camera in soft, uniform light with no shadows, filling the frame evenly, with no props, border or writing. Lay it out as a regular grid of exactly [four] by [four] [square stone tiles], identical in size, divided by thin straight [grout lines]. Grout lines must also sit right on the top, bottom, left and right borders of the image, so copies placed side by side join invisibly.

If edge joints don't line up, crop to the outermost joint lines and resize.

### 10.4 Check every tile

```python
def preview_3x3(img, out):
    save(np.tile(img, (3, 3, 1)), out)          # look: blotches repeat, seams show

def seam_ratio(img):
    inner = np.abs(np.diff(img, axis=1)).mean()
    edge = np.abs(img[:, 0] - img[:, -1]).mean()
    return edge / max(inner, 1e-6)               # ~1 invisible; > 1.5 fails. Check both axes
```

Pass = seam ratio ≤ 1.5 on both axes (`img.transpose(1, 0, 2)`), no repeating blotch in the 3×3 preview, and right in-game from where the player stands at the real repeat size.

### 10.5 Height, normal and packed maps

1. **Height by edit:** send the finished colour back:
   > Convert this texture into a greyscale height map. Keep every feature exactly where it is and the layout unchanged. Brightness means height: grooves, seams, cracks and holes go dark; studs, stones, plates and ridges go bright. Pure height only: no shading, no cast shadows, no colour, with soft clean transitions.
2. **Tile the height** (10.2, no flatten); remove its broad slope (4×4 grid); centre on mid-grey; add 35% of the colour's fine detail (luma minus a radius-3 blur of luma) so relief lines up with paint.
3. **Normal and packed maps:**

```python
def normal_map(h, relief=1.0, green_up=True):
    h = gaussian_filter(h, 1, mode="wrap")
    dx = (np.roll(h, -1, 1) - np.roll(h, 1, 1)) * relief * 4
    dy = (np.roll(h, -1, 0) - np.roll(h, 1, 0)) * relief * 4
    n = np.stack([-dx, dy if green_up else -dy, np.ones_like(h)], -1)
    n /= np.linalg.norm(n, axis=-1, keepdims=True)
    return n * 0.5 + 0.5

def orm_map(h, rough=0.5, rough_var=0.2, metal=0.0):
    """R occlusion, G roughness, B metal (glTF order)."""
    around = gaussian_filter(h, 9, mode="wrap")
    ao = np.clip(1 - 2.6 * np.clip(around - h, 0, None), 0, 1)
    r = np.clip(rough - 4 * rough_var * np.clip(h - around, 0, None), 0.04, 1)   # raised parts shinier
    return np.stack([ao, r, np.full_like(h, metal)], -1)
```

| Convention | Rule |
|---|---|
| Colour space | Colour map sRGB; height, normal, packed map **linear** (sRGB off at import) |
| Normal handedness | Green-up for glTF, three.js, Godot, Unity; `green_up=False` for Unreal/DirectX tools. Test: a bump looks lit from the light's side |
| Packing | R occlusion, G roughness, B metal for glTF/three.js/Godot ORM. Unity standard: metal in R, smoothness (1 − roughness) in alpha |

**Four numbers per surface:**

| Surface | Relief | Roughness | Variation | Metal |
|---|---|---|---|---|
| Worn steel | 0.9 | 0.46 | 0.3 | 0.8 |
| Tread plate | 2.2 | 0.45 | 0.3 | 0.85 |
| Red vinyl | 1.2 | 0.52 | 0.16 | 0 |
| Towelling | 2.0 | 0.95 | 0.04 | 0 |

Usable ranges: relief 0.5–2.4, roughness 0.38–0.95, variation 0.04–0.3, metal 0–0.9. Start mid-range; tune under a moving light in-game. Ship colour, normal and packed as three WebP files.

### 10.6 Wear masks and the UI grain

- **Wear masks** (3D with many surfaces): chipped paint, scratches and downward streaks as white on black, grime as a soft grey cloud. Tile each, stretch contrast, pack into the four channels of one texture. A few clean materials then cover a level without looking new.
- **UI grain:** one fine metal or paper grain, desaturated, cut from the middle, shrunk to 256 px, centred on mid-grey. The engine tints it per panel: every plate and button gets texture from one file.

---

## 11. 2D sizing, pixel art and animation

### 11.1 Size and position

1. Fix pixels per tile first (e.g. 32). Every size follows.
2. Each item's size in tiles is in the manifest (crate 1×1, stall 3×2). Pack at that size. **Never enlarge** a generated item; regenerate bigger.
3. Anchor at bottom centre for anything standing; fixtures get a footprint in tiles.
4. One view sentence for everything floor-standing (3.2).
5. One level grid (JSON or the engine's tilemap) that drawing and collision both read.
6. Wall and counter runs as middle, end and corner pieces on one sheet; check joins as a 3×3 repeat.
7. Contact shadows in code.

### 11.2 Pixel art from a generator

Generated "pixel art" is rarely on a real grid. Downscale by the pixel size with box or nearest filtering, map every pixel to the palette, display at an integer scale with nearest filtering. Check at 1×: half-pixels and soft gradients are the tell.

### 11.3 Animation: routes in order

1. **Motion in code on one sprite:** squash and stretch, bob, tilt, tweens, flashes.
2. **A parts rig** (12.5): one sheet of parts posed by code.
3. **Video to frames:** a short clip generated from the approved still; extract frames, cut background, align to one box (8.4), pack. Expect to reject some clips.
4. **Single frames one at a time** from the approved baseline with pose edits, one common box.
5. **A frame grid in one image:** trial only; the model redraws the character per cell and registration jumps.

Play every animation at quarter speed in the game before accepting it.

---

## 12. The hero character

The element the player watches most gets the most faithful rebuild: silhouette, proportions, colours, and motion that reacts. Never a capsule, a primitive or a pasted cut-out (it smears and mirrors badly).

The gate in the Core decides whether it's done.

### 12.0 Building the hero in code ($0)

The usual failure is a hero that is right part by part and still reads as stacked cylinders and balls. `loft` makes one smooth, closed surface through rings of different widths, so a torso, sleeve or leg is a single shape:

```js
// three.js. rings from one end to the other: { p: [x, y, z], rx, rz } = centre and half-widths.
// One closed, smooth surface: use it for torso, limbs, neck, tail, boots, sleeves.
function loft(rings, { sides = 20, steps = 6, across = [1, 0, 0], colour = () => [1, 1, 1] } = {}) {
  const V = (a) => new THREE.Vector3(...a), curve = new THREE.CatmullRomCurve3(rings.map(r => V(r.p)));
  const n = (rings.length - 1) * steps, pos = [], col = [], idx = [];
  const put = (v, t, a) => { pos.push(v.x, v.y, v.z); col.push(...colour(t, a)); };
  for (let i = 0; i <= n; i++) {
    const t = i / n, k = Math.min(Math.floor(i / steps), rings.length - 2);
    const f = i / steps - k, s = f * f * (3 - 2 * f), A = rings[k], B = rings[k + 1];
    const rx = A.rx + (B.rx - A.rx) * s, rz = A.rz + (B.rz - A.rz) * s;
    const c = curve.getPoint(t), T = curve.getTangent(t);
    const u = V(across).addScaledVector(T, -V(across).dot(T)).normalize(), v = T.clone().cross(u);
    for (let j = 0; j < sides; j++) {
      const a = j / sides * Math.PI * 2;
      put(c.clone().addScaledVector(u, Math.cos(a) * rx).addScaledVector(v, Math.sin(a) * rz), t, a);
    }
  }
  for (let i = 0; i < n; i++) for (let j = 0; j < sides; j++) {
    const a = i * sides + j, b = i * sides + (j + 1) % sides;
    idx.push(a, b, b + sides, a, b + sides, a + sides);
  }
  const lo = pos.length / 3; put(curve.getPoint(0), 0, 0); put(curve.getPoint(1), 1, 0);   // end caps
  for (let j = 0; j < sides; j++) {
    const q = (j + 1) % sides;
    idx.push(lo, q, j, lo + 1, n * sides + j, n * sides + q);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute("position", new THREE.Float32BufferAttribute(pos, 3));
  g.setAttribute("color", new THREE.Float32BufferAttribute(col, 3));
  g.setIndex(idx); g.computeVertexNormals();
  return g;                                  // material: vertexColors: true
}
```

```js
// a torso that narrows at the waist, widens at the chest and runs into the neck
const torso = loft([
  { p: [0, 0, 0], rx: .17, rz: .13 }, { p: [0, .15, 0], rx: .145, rz: .11 }, { p: [0, .36, .03], rx: .2, rz: .13 },
  { p: [0, .5, .03], rx: .21, rz: .115 }, { p: [0, .57, .02], rx: .1, rz: .08 }, { p: [0, .68, .02], rx: .055, rz: .055 },
], { colour: t => [.5 + .4 * t, .46 + .4 * t, .38 + .38 * t] });   // darker toward the waist
```

For a part that runs sideways along X, pass `across: [0, 0, 1]`.

- **Vary the width along every part:** shoulder, elbow, wrist; hip, knee, ankle. A constant width reads as a pipe.
- **Round off free ends.** A loft stops in a flat cut. End it with one or two much smaller rings, and start a sleeve or thigh well inside the body, or the shoulder shows a square edge.
- **Hide the joins.** Sink each part into the next and cover the seam with something the design already has: a belt, cuff, collar, strap or boot top.
- **Limbs that bend:** one loft per limb, rebuilt or skinned from the joint positions (12.4), not two rigid tubes.
- **Cloth is a shape first.** Pose the cape or coat to the picture's silhouette, with folds and a shaped hem, then add movement around that pose. A pure simulation drapes wherever it likes and loses the silhouette.
- **Hair and straw need a broken edge:** overlapping strands or cards, not a cluster of balls.
- **Colour varies within a part:** darker in folds and under edges, lighter on top, so no part is one flat fill.

### 12.1 Hero checklist (2D and 3D)

Done when every line is visible in a capture or motion strip (17):

| Behaviour | Starting values |
|---|---|
| **Idle breathes** | 1–2% scale or a 1–2 px bob at 0.3–0.5 Hz; a glance or fidget every 4–8 s |
| **Anticipation** before every big action | 60–120 ms wind-up pose (crouch, draw back) unless the genre demands instant response; then the action starts on the input frame and the anticipation goes into the follow-through |
| **Squash on landing**, stretch on take-off | y 0.85 / x 1.15 over 60–80 ms, recover over 120 ms |
| **Hit reaction** | 1–2 frames of white flash, 50–80 ms hit pause, knockback toward the hit's direction, a hurt face |
| **Win and lose poses** | A distinct pose and face for each, held until the results screen |
| **Feet don't slide** | Step rate from real speed (12.4) |
| **Faces change** | Mood cells and a blink every 2–6 s for 100–150 ms (12.4) |
| **Reads at thumbnail** | Silhouette and two palette colours identifiable at 1/4 size |

### 12.2 3D: concept, model sheet, cut

1. **Concept:** one whole figure on plain white, in the style sentence.
2. **Four-view sheet** by edit of the concept, at 4K and 16:9:

> Using this exact character, make a clean turnaround sheet to build a 3D model from. Do not change its design, proportions or colours. Show the whole body four times side by side in a single row, with generous blank space between the figures. Every figure is drawn at the same size, standing on one shared ground line, with the tops of the heads level. From left to right: 1. FRONT, looking straight at the viewer. 2. LEFT SIDE, a true profile pointing to the LEFT edge of the image. 3. BACK. 4. RIGHT SIDE, a true profile pointing to the RIGHT edge. The same pose in all four: a broad, symmetrical A-pose with straight arms angled about 45 degrees away from the body, open space between each arm and the torso, and the hands clear of the legs; straight legs set slightly apart with space between them. The face is left completely blank and smooth. Smooth stylised shading, soft uniform studio lighting with no shadows, flat matte colours, no outlines, nothing cast on the ground. Plain pure white background. No writing, captions or numbers anywhere.

Arms touching the body fuse in the mesh and defeat the rig; a painted face can never change; flat light becomes the texture, so any shadow is permanent.

3. **Cut to four squares** of one scale:

```python
def cut_views(path, n=4, ink_below=236/255, col_frac=0.004, join_frac=0.012, min_w=0.04, out_px=1536):
    rgb = load(path, "RGB")
    ink = (rgb < ink_below).any(-1)
    H, W = ink.shape
    cols, runs, x = ink.mean(0) > col_frac, [], 0
    while x < W:
        if not cols[x]:
            x += 1; continue
        s = x
        while x < W and cols[x]:
            x += 1
        if runs and s - runs[-1][1] < join_frac * W:
            runs[-1][1] = x                               # join a loose hand to its figure
        else:
            runs.append([s, x])
    figs = [r for r in runs if r[1] - r[0] > min_w * W]
    if len(figs) != n:
        raise SystemExit(f"found {len(figs)} figures, expected {n}: look at the sheet")
    rows = np.where(ink.any(1))[0]
    top, bot = rows[0], rows[-1] + 1                      # one top and bottom for all views
    side = int(1.08 * max(bot - top, max(e - s for s, e in figs)))
    views = []
    for s, e in figs:
        canvas = Image.new("RGB", (side, side), "white")
        crop = Image.fromarray((rgb[top:bot, s:e] * 255).astype(np.uint8))
        canvas.paste(crop, ((side - (e - s)) // 2, (side - (bot - top)) // 2))
        views.append(canvas.resize((out_px, out_px), Image.LANCZOS))
    return views                                          # front, left, back, right

def arm_gap_ok(front, band=(0.35, 0.55), ink_below=236/255):
    """Rows between shoulders and hips should cross the figure as 3+ runs: arm, torso, arm."""
    ink = (np.asarray(front.convert("RGB")).astype(np.float32) / 255 < ink_below).any(-1)
    ys = np.where(ink.any(1))[0]; t, h = ys[0], ys[-1] - ys[0]
    runs = [int((np.diff(ink[y].astype(np.int8)) == 1).sum() + ink[y, 0])
            for y in range(int(t + band[0] * h), int(t + band[1] * h))]
    return np.mean(np.array(runs) >= 3) > 0.6             # move the band down for big-headed figures
```

`arm_gap_ok` false → fix the sheet before paying for a mesh. Look either way.

### 12.3 3D: mesh, cleanup, rig

**Mesh:** send the four views (front, left, back, right) to multiview-to-3D (section 2). Show the owner the exact images and price first; a different image is a new approval.

**Mesh QA:**

| Check | Pass when |
|---|---|
| Triangles | Mobile hero 5k–15k, desktop hero 20k–50k, props 300–3k. A 5M result decimated to 30k still looked right |
| Scale and origin | Metres; height matches the placeholder; origin at the feet, centred |
| Facing | glTF: +Z forward, +Y up; rotate once at import, never in game code |
| Back and underside | Turn it under one light: generated backs are often mushy |
| Normals and holes | No inside-out faces or visible holes |
| Textures and materials | ≤ 2048 px; few materials, shared with the set |
| Re-import proof | Swap it in for the placeholder, replay the same input: collision and timing unchanged |

**Rig by script** (Blender headless, two-legged A-pose bodies):

- **Prepare:** one skin, coincident points welded, on the ground, game height, centred, facing forward (the toes tell which way); decimate if over 110% of target.
- **Find joints from the shape:** neck = the narrowest height between 50% and 82% of body height. Armpit: start at each hand and slice upward, following the gap between arm and trunk; the armpit is where it closes (no gap found → stop: the sheet needs arms away from the body). Shoulder on the arm's own axis under the shoulder top. Elbow at 30% and wrist at 60% of shoulder-to-fingertip. Crotch = lowest height where the body crosses the centre line; hips just above; ankles at ~10% of height; knees halfway between hip and ankle.
- **15 joints:** hips, torso, head; per side upper arm, forearm, hand, thigh, shin, foot. Torso and thighs hang from hips; head and upper arms from torso.
- **Weights:** each joint's share ramps smoothly across its boundary over ~5% of body height at elbows and knees; smooth 3 times along mesh edges; normalise so each vertex sums to 1.
- **Out:** GLB with skeleton, Y up, textures ≤ 2048 px (WebP). A sidecar JSON with joint positions, hand and palm directions, head box, nose point and toes, which the game reads instead of re-measuring. Render rest plus two action poses as the check.

**Hard parts** (armour, helmets, packs): generate the **bare body** (edit: "remove all [armour]; keep proportions exactly; arms 30° out with clear gaps; once, from the front, on white"), mesh and rig that, then build the hard parts by script (13), each parented to one joint. **Several players, one body:** recolour in the material; draw cloth weaves neutral grey so they lie over any colour.

### 12.4 Motion: poses, IK, planted feet, faces

- **A pose is a set of targets**, not 15 rotations: hip position and lean, spine and head turn, each hand and foot position, which way each elbow and knee points, palm and finger direction, foot tip.
- **A two-bone solver places each limb every frame.** Clamp reach at 99.9% of limb length. A hand target can be an object, so the hand follows what it holds. Same maths in 2D, and in 3D within the plane of root, target and hint.

```js
// root, target: {x, y}; a, b: bone lengths; bend: +1 or -1 picks the side the elbow/knee goes
function twoBone(root, target, a, b, bend = 1) {
  const dx = target.x - root.x, dy = target.y - root.y;
  const d = Math.hypot(dx, dy) || 1e-6, ux = dx / d, uy = dy / d;
  const reach = Math.min(Math.max(d, Math.abs(a - b) + 1e-4), 0.999 * (a + b));
  const along = (a * a - b * b + reach * reach) / (2 * reach);
  const up = Math.sqrt(Math.max(0, a * a - along * along)) * bend;
  return { joint: { x: root.x + ux * along - uy * up, y: root.y + uy * along + ux * up },
           end:   { x: root.x + ux * reach, y: root.y + uy * reach } };
}
```

- **Actions are poses in code** (strike, roll, carry, cast), blended over 80–200 ms.
- **Steps are code.** Stride ≈ 1.2–1.6 × leg length for a walk; steps per second = speed / stride. A planted foot stays at its world point; the swing foot lands ahead at body position + velocity × half a stance time. Feet never slide.
- **Start with code alone.** A stepping walk and one pose per action need no clips. Add motion capture only if movement looks stiff: store clips as targets (positions as offsets from rest divided by leg length, directions as unit vectors), take out forward travel so clips run on the spot, start each walk loop on the left-foot plant, and layer only lean, twist and arm swing over the coded steps. Check clip licences.
- **Faces as cells:** one 8×4 sheet: a row of eyes, a row of brows, a row of mouths, a row of extras (beard, visor states). The head's material draws one cell of each, placed from the nose point. Pick cells by mood; blink by swapping eyes for 100–150 ms every 2–6 s. Make the sheet with fixed cells (8).

### 12.5 2D: the parts sheet

- A 4×3 grid on a key colour: head, torso, upper arm, forearm, hand, thigh, shin, foot, plus cells for hat, held tool, extras. Every part complete, unbent, with rounded ends that overlap the part they join. One arm and one leg serve both sides.
- One sheet per facing the game shows (top-down: front, back, one side mirrored), each made with the anchor attached; attach the first finished sheet to every later one.
- Cut with fixed cells (8.2). Beside each rect record a **hand-set pivot** as a fraction of the part's box: where it attaches to its parent.
- Code poses parts with `twoBone` for arms and legs and draws them back to front in a fixed order per facing. Faces are swappable cells.
- Several players from one design: draw colour-changing parts in neutral grey and multiply by each player's colour.

### 12.6 More characters in the same style

Attach the hero and ask for the same proportions, scale and rendering. Write one template with slots (clothes, colours, head, details), fill it about four ways, and draw each design front, three-quarter and back on one picture. Compare on a contact sheet; the chosen one gets its own must-keep list (3.5).

---

## 13. 3D kit built by script

**Build the world in this order:** ground, sky, light and haze first, then landmarks, then props, then filler. Those first four cover most of the screen, so check them against the picture before you place anything on them.

Anything with exact sizes, flat faces or repeats (walls, floors, rails, crates, machines, armour plates) is built by code: free, finished-looking, cheap to render. The script follows the concept (6); surfaces (10) go on its faces.

- **About a dozen builders:** bevelled box, cylinder, tube swept along a path, turned profile (a tube on a straight line), prism from an outline with holes, ball, ring, flat card, row of bolts.
- **Bevel every box edge** by 12 mm, or 45% of its thinnest side if that is less. Smooth shading; edges sharper than ~45° stay hard; normals weighted by face area so flat faces stay flat beside their bevels.
- **Tubes:** 20 points round for a pole, 6–10 for a bolt or thin rod.
- **UVs at 1 unit per metre:** project each face along the axis it faces most; round a tube, the circumference in metres, along it the length. A material's grain is the same size on every object, and the game sets how many metres one texture repeat covers.
- **Few materials:** a prop adds faces to one list per material. Merge everything static across the level into one mesh per material (about a dozen). Paint colour on vertex corners, so a new colour needs no new material. In the file a material is just a name; the game binds textures to names at load.
- **Baked shade:** from each vertex cast 14 rays over the hemisphere, 0.55 m long; store openness in the vertex colour's alpha; materials darken by it.
- **Collision from the same script:** boxes by two corners, bars by two ends and a radius, posts and blocks for walking. Tag each with a material that sets bounce and hit sound. Write measurements, solids and the walkable area to a JSON file beside the mesh, so what you see and what you bump into can't drift.
- **Anything that moves** is its own named object. **Printed detail** goes on flat cards using atlas rects (8.5).
- **Out:** GLB, modifiers applied, Y up, UVs, normals and vertex colours, no cameras or lights, plus the JSON.
- **Check:** render each prop from two opposite sides; print its size in metres and its triangle count. Check the level in-game.

**Starter (Blender 4.1+, headless):** `blender -b --factory-startup --python kit.py -- out.glb`

```python
import bpy, sys, math
from mathutils import Vector

def box(name, size, at, mat):
    bpy.ops.mesh.primitive_cube_add(size=1, location=at)
    ob = bpy.context.object; ob.name = name
    ob.scale = size; bpy.ops.object.transform_apply(scale=True)
    bev = ob.modifiers.new("bevel", "BEVEL")
    bev.width = min(0.012, 0.45 * min(size)); bev.segments = 2
    bev.limit_method = "ANGLE"; bev.angle_limit = math.radians(30)
    ob.modifiers.new("wn", "WEIGHTED_NORMAL").keep_sharp = True
    bpy.ops.object.shade_smooth_by_angle(angle=math.radians(45))
    bpy.ops.object.mode_set(mode="EDIT"); bpy.ops.mesh.select_all(action="SELECT")
    bpy.ops.uv.cube_project(cube_size=1.0, scale_to_bounds=False)   # 1 UV unit per metre
    bpy.ops.object.mode_set(mode="OBJECT")
    ob.data.materials.append(bpy.data.materials.get(mat) or bpy.data.materials.new(mat))
    return ob

bpy.ops.wm.read_factory_settings(use_empty=True)
solids = []
for i in range(5):                                         # example: a row of crates
    p = (i * 1.2, 0, 0.4)
    box(f"crate_{i}", (0.8, 0.8, 0.8), p, "wood_planks")
    solids.append({"kind": "box", "min": [p[0]-0.4, p[1]-0.4, 0], "max": [p[0]+0.4, p[1]+0.4, 0.8], "mat": "wood"})
out = sys.argv[sys.argv.index("--") + 1]
bpy.ops.export_scene.gltf(filepath=out, export_format="GLB", export_apply=True, export_yup=True)
open(out.replace(".glb", ".json"), "w").write(__import__("json").dumps({"solids": solids}))
```

Merge by material with `bpy.ops.object.join()` per material before export. For the baked shade, either cast the rays per vertex with `scene.ray_cast` or bake AO to the colour attribute in Cycles with the AO distance at 0.55 m.

**No Blender (browser games):** build the same kit at load from the engine's primitives (rounded-box geometry, merged per material, instanced repeats), with UVs scaled to world metres and colliders built from the same numbers.

---

## 14. FX

**Code first.** Particles, shaders, tweens and screen effects cost nothing, stay sharp, tint and time to gameplay, and use the palette.

| Effect | Free route | If you generate |
|---|---|---|
| Hit flash, shockwave, ring | Shader, or a scaled code-drawn soft circle | Rarely needed |
| Sparks, dust, debris | Particles with a tiny code-drawn sprite | A small sheet of shapes (8), white on black |
| Smoke, steam, fire, magic | Particles with a soft noise texture; scrolling-noise shader | White on pure black; additive, or brightness as alpha (7.6) |
| Explosion flipbook | Layered particles | A frame sequence (11.3 warnings apply) |
| Glow and bloom | Engine post-processing (watch the frame budget) | No |

- Generate effects white or grey; tint in the engine.
- Picture, sound and motion on the same frame. An effect without its sound and hit-pause is half an effect.
- Every particle fades out and is pooled. Large soft stacked particles are a top cause of frame drops (20.4).

---

## 15. Sound effects

### 15.1 The manifest

One entry per cue. Every player input, hit, warning, loss and win gets a cue; an input with no sound feels broken.

| Field | Before drawing | After listening |
|---|---|---|
| `intent` | what, where, how often, what it must not be | |
| `dur`, `influence`, `loop` | seconds to ask for; prompt influence 0.5–0.7; loop for sustained sounds | |
| `prompts` | 2–9 prompts in different words (repeat a line for another take of the same words) | |
| `use`, `slice`, `drop` | | chosen candidates; settings for cutting many hits; takes to leave out |
| `rms`, `maxS`, `lp`, `gain` | | loudness target dB; longest take s; low-pass Hz; mix level dB |

An intent and a prompt:

> **Intent:** A steel sword striking a stone pillar in a hot dungeon. Wanted: separate single strikes, light to heavy. A bright metallic clang with a gritty stone crunch underneath and a short, dry decay; no long ring. Plays on every hit, so it must not tire the ear.
>
> **Prompt:** a steel sword striking a rough stone column in a large stone hall, eight separate strikes from light to heavy with a clear pause between each, close microphone, no voices, no music

**Prompt moves:** name the source, surface, room and microphone; ask for separated repeats (one request, many takes); say what's absent (no voices, crowd, music, reverb tail, ringing); ask for a little more time than needed; say in the intent if it plays constantly. Make short musical stings (win, combo, level clear) and creature noises (roars, groans, growls) with the sound-effects model too.

**Free route:** sfxr-family generators, or oscillator + noise + envelope code; CC0 libraries with the licence recorded per file. **Low tones under the biggest hits** make them land, paid or free:

```js
// a pitched-down sine thump layered under a big hit (Web Audio)
function thump(ctx, at = ctx.currentTime, { hz = 55, len = 0.25, db = -10 } = {}) {
  const o = ctx.createOscillator(), g = ctx.createGain();
  o.frequency.setValueAtTime(hz * 2, at);
  o.frequency.exponentialRampToValueAtTime(hz, at + 0.06);
  g.gain.setValueAtTime(10 ** (db / 20), at);
  g.gain.exponentialRampToValueAtTime(1e-4, at + len);
  o.connect(g).connect(ctx.destination); o.start(at); o.stop(at + len);
}
```

### 15.2 Cut, level, loop

Decode to mono 44.1 kHz and remove DC offset first.

```python
import soundfile as sf

def db(x):
    return 20 * np.log10(np.maximum(x, 1e-9))

def trim(x, sr, floor_db=-45):
    keep = np.where(db(np.abs(x) / np.abs(x).max()) > floor_db)[0]
    y = x[max(0, keep[0] - int(0.002 * sr)): keep[-1] + 1].copy()
    fi, fo = int(0.0015 * sr), max(1, int(0.3 * len(y)))
    y[:fi] *= np.linspace(0, 1, fi)                  # 1.5 ms fade in: no click
    y[-fo:] *= np.linspace(1, 0, fo)                 # fade out over the last 30%
    return y

def hit_starts(x, sr, step_ms=2, within_db=30, rise_db=10, look_ms=30, gap_ms=100):
    hop = int(sr * step_ms / 1000)
    lvl = db(np.sqrt((x[: len(x) // hop * hop].reshape(-1, hop) ** 2).mean(1)))
    look, starts = int(look_ms / step_ms), []
    for i in range(1, len(lvl)):
        quiet = lvl[max(0, i - look): i].min()
        if lvl[i] >= lvl.max() - within_db and lvl[i] >= quiet + rise_db \
                and (not starts or (i - starts[-1]) * step_ms >= gap_ms):
            starts.append(i)
    return [s * hop for s in starts]

def level(x, sr, target_db=-18, peak_db=-1):
    win = int(0.05 * sr)
    loudest = np.sqrt(np.convolve(x ** 2, np.ones(win) / win, "valid").max())
    gain = min(10 ** ((target_db - db(loudest)) / 20), 10 ** (peak_db / 20) / np.abs(x).max())
    return x * gain                                  # no compression, no limiting

def loop_seam(x, sr, fade_s=0.6):
    n = int(fade_s * sr)
    t = np.linspace(0, np.pi / 2, n)
    head = x[:n] * np.sin(t) + x[-n:] * np.cos(t)    # the cut end fades into the start
    return np.concatenate([head, x[n:-n]])
```

- **Takes from many hits:** from 4 ms before each start to the last point within 40 dB of that take's peak, at most 300 ms and ending 6 ms before the next hit; drop takes under 60 ms; fade in 1 ms, out over the last 30%. Raise `gap_ms` for slow repeats (a bounce: 250 ms).
- **Loudness:** loudest 50 ms at -18 dBFS by default; span -26 (quietest menu tick) to -11 (biggest impact); peaks ≤ -1 dB.
- **Sustained sounds** (fire, lava): ask with loop on, then `loop_seam`; pack with no silence; start at a random point and fade in and out.
- **Listen to every loop join:** last 3 s followed by first 3 s, as one file.
- **Audio sprites** (web): one AAC per cue, mono 44.1 kHz 48 kbit/s: 0.05 s silence, then each take + 0.15 s silence. Store each take's start and length plus a mark (first sample ≥ 0.003 full scale, before encoding); after decoding, re-find it and shift every position by the difference.

### 15.3 Playback variation

```js
// one cue = { takes: [...], minGapMs: 45, last: -1, lastAt: 0, recent: [] }
function playCue(cue, strength = 1) {
  const now = performance.now();
  if (now - cue.lastAt < cue.minGapMs) return;               // retrigger limit
  let i = Math.floor(Math.random() * cue.takes.length);
  if (cue.takes.length > 1 && i === cue.last) i = (i + 1) % cue.takes.length;  // never twice running
  cue.recent = cue.recent.filter(t => now - t < 2000); cue.recent.push(now);
  const crowd = Math.max(0, cue.recent.length - 6);           // busy? down by up to 4 dB
  const semis = (Math.random() * 2 - 1) * 0.4;                // ±0.4 semitone
  const gainDb = (Math.random() * 2 - 1) - Math.min(4, crowd) + 20 * Math.log10(strength);
  play(cue.takes[i], { rate: 2 ** (semis / 12), gainDb, lowpassHz: 2000 + 18000 * strength });
  cue.last = i; cue.lastAt = now;
}
```

One gameplay strength drives loudness and a low-pass, so a soft hit is also a duller one.

### 15.4 Blind listening

Choosing by file name or waveform picks wrong sounds.

1. Copy each cue's candidates under random names; keep the key separately.
2. Add a **spoiled control** to at least one group: a candidate with a heavy low-pass and three clicks.
3. When reviewing cut takes, add a **duplicate**: one take under two names.
4. Give the listener (an audio-capable model with read-only access, the owner, or a person they pick) this brief:

> You are a strict game sound designer reviewing candidates for [game and setting]. Judge only by listening: open each file and hear it. Run no commands and change no files. File names are random and mean nothing; there are [N] files.
>
> For each file: a score from 1 to 10 against its group's intent; what's wrong (clicks or pops, abrupt or overlong tails, mud, harshness, hiss, a cheap stock-library feel, wrong material, too long, unwanted voices, crowd or music); what's good. Then name the best file in each group and why. **8 or more means ready to ship in a polished game.** Plain text, one section per group, files in the order listed.
>
> Group 1 "[cue]". Intent: [intent]. Files: [random names].

5. **The review counts only if** the spoiled control scores lowest in its group and the duplicate pair are within one point. Otherwise discard it.
6. **Ship bar:** the chosen take of each cue scores 8+. A cue with no 8 gets new prompts (one changed hypothesis, 22.3).

### 15.5 When you can't listen

Say so; don't guess.

- Measure: not silent or clipped, expected length, starts within a few ms, loudness near target, no DC offset, loops join without a level jump.
- Owner present: a pack (A, B, C per cue, with intent) and one question: "Which per cue? I'd pick B for jump."
- One-shot: wire what passes the measurements; list "chosen by measurement, not by ear" as open in `NEXT.md` and the final reply.

### 15.6 The mix

Listen to rendered short scenes with music and effects together. Effects above music; music ducks under big moments; leave silence so key sounds land. Per-cue gain in the manifest; separate music and effects volumes.

---

## 16. Music

Background loops that sit under play: one piece per request (menu, play, final stretch). The final stretch raises tension so the end of a run feels different from its middle.

1. **Intent:** where it plays, tempo, instruments, mood, what to keep out.
2. **Free route:** CC0 or suitably licensed tracks, or generative music in code.
3. **Prompt** (~2 minutes, instrumental forced):

> Instrumental [genre] at [tempo] BPM for [where it plays]. [Instruments, each with a word or two of character.] No vocals, no lead melody, no solos; steady and unobtrusive from first bar to last, no intro build, no ending fade.

4. **Make the loop in code** (one piece in 4/4 between 70 and 130 BPM):

```python
def find_loop(x, sr, bpm_range=(70, 130), start_after=8.0, keep_tail=6.0):
    """x: samples (mono or stereo). Returns a loop that ends running straight into its own start."""
    mono = x.mean(1) if x.ndim == 2 else x
    hop = int(0.01 * sr)                                       # 10 ms steps
    n = len(mono) // hop
    lvl = np.sqrt((mono[: n * hop].reshape(n, hop) ** 2).mean(1)) + 1e-9
    onset = np.concatenate([[0], np.maximum(np.diff(np.log(lvl)), 0)])   # rises only
    idx = np.arange(n, dtype=float)
    at = lambda t: np.interp(t, idx, onset, right=0.0)

    def score(bpm):
        beat = 6000.0 / bpm                                    # beat length in 10 ms steps
        return sum(w * (onset * at(idx + k * beat)).sum() for k, w in ((1, 1), (2, .5), (4, .5)))
    bpms = np.arange(bpm_range[0], bpm_range[1] + 1e-9, 0.05)
    bpm = bpms[int(np.argmax([score(b) for b in bpms]))]

    beat_s = 60.0 / bpm
    offs = np.arange(0, beat_s, 0.005)                         # beat phase, 5 ms steps
    beats = lambda o: np.arange(o, n * 0.01, beat_s) / 0.01
    off = offs[int(np.argmax([at(beats(o)).sum() for o in offs]))]

    bar = 4 * beat_s                                           # a bar line every 4th beat
    start = off + np.ceil((start_after - off) / bar) * bar
    bars = int((len(mono) / sr - keep_tail - start) // bar)
    s0, e0 = int(start * sr), int((start + bars * bar) * sr)

    w = int(2 * sr)                                            # nudge the end ±30 ms to match the start
    ref = mono[s0 - w: s0]
    cands = range(e0 - int(0.03 * sr), e0 + int(0.03 * sr) + 1)
    e = max(cands, key=lambda c: float(np.dot(mono[c - w: c], ref)))

    loop = x[s0:e].astype(np.float64).copy()
    m = int(2 * beat_s * sr)                                   # cross-fade over the last two beats
    ramp = np.linspace(0, 1, m)
    ramp = ramp[:, None] if x.ndim == 2 else ramp
    loop[-m:] = loop[-m:] * (1 - ramp) + x[s0 - m: s0] * ramp  # ...into the audio just before the start
    return loop, bpm
```

5. **Level:** loudest 1 s at -16 dBFS, or lower if a peak would pass -1 dB; keep stereo; AAC 128 kbit/s.
6. **Listen to the join:** last 8 s followed by first 8 s, as one file. If the tempo search disagrees with the tempo you asked for by more than 2 BPM, use the asked tempo and check by ear (or mark it unchecked).
7. **In the game:** a music gain around -17 dB under the slider; duck a further 4–10 dB for 0.5–2 s under big moments (a kill, a win).

Odd metres, tempo changes, adaptive layers and beat-synced stingers are outside this recipe.

---

## 17. The capture harness

Every visual check in this file (contact sheets in context, the look-match, the hero checklist, low-effort signs, the first-30-seconds check) uses the same repeatable captures: same state, same seed, same time step, same camera. Build this before the first look pass.

**In the game (dev builds only), one `window.__dev` API beside `window.__perf` (20.1):**

```js
// Enable with ?dev=1&state=boss-phase2&seed=7&freeze=1  (never in a release build)
const q = new URLSearchParams(location.search);
if (q.has("dev")) {
  const dev = window.__dev = {
    frozen: q.has("freeze"),                   // the loop stops advancing by itself; step() drives time
    dt: 1 / 60,
    start(state = q.get("state") || "title", seed = +(q.get("seed") || 1)) {
      game.reset(seed); game.enter(state);     // your game: deterministic reset + jump to a named state
    },
    step(n = 1) { for (let i = 0; i < n; i++) game.update(dev.dt); game.render(); },
    hold(cam) { game.camera.hold = cam; },     // a named shot or {pos, lookAt}; null releases
    hud(on) { game.hud.visible = on; },
    state() { return game.testState(); },      // score, health, position, win/lose (the brief's test hook)
    png() { game.render(); return game.canvas.toDataURL("image/png"); },
    strip(frames = 6, every = 8) {             // motion frames side by side
      const c = game.canvas, out = document.createElement("canvas");
      out.width = c.width * frames; out.height = c.height;
      const g = out.getContext("2d");
      for (let i = 0; i < frames; i++) { dev.step(every); g.drawImage(c, i * c.width, 0); }
      return out.toDataURL("image/png");
    },
  };
  dev.start();
}
// in the main loop:  if (!window.__dev?.frozen) game.update(dt);  game.render();
```

Create WebGL contexts with `preserveDrawingBuffer: true` in dev builds so `toDataURL` never returns a blank frame. Name the states you need once: `title`, `play-10s`, `quarter`, `half`, `end`, `busiest`, `hit`, `lose`, `win`, `results`.

**The driver (Playwright), saving to `asset-src/review/`:**

```js
// node capture.mjs http://localhost:5173 shots.json 1920 1080
import { chromium } from "playwright";
import fs from "node:fs";
const [url, list, w = 1920, h = 1080] = process.argv.slice(2);
const shots = JSON.parse(fs.readFileSync(list, "utf8"));   // [{name, state, seed, steps, cam, hud, strip, every}]
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: +w, height: +h } });
fs.mkdirSync("asset-src/review", { recursive: true });
for (const s of shots) {
  await page.goto(`${url}?dev=1&freeze=1&state=${s.state}&seed=${s.seed ?? 1}`);
  await page.waitForFunction(() => window.__dev);
  const data = await page.evaluate(s => {
    if (s.cam) __dev.hold(s.cam);
    if (s.hud === false) __dev.hud(false);
    __dev.step(s.steps ?? 1);
    return s.strip ? __dev.strip(s.strip, s.every ?? 8) : __dev.png();
  }, s);
  fs.writeFileSync(`asset-src/review/${s.name}.png`, Buffer.from(data.split(",")[1], "base64"));
}
await browser.close();
```

- Size the viewport to the picture's aspect ratio for look captures.
- Capture the shots a change could affect **before and after it**, from the same list; keep the pair. Capture the full list at the end of each pass.
- Frozen, fixed-step captures are for looks. Frame time needs real time on a real GPU in a visible window (20.2).
- Other engines: the same API as a debug command line or test runner (state, seed, fixed step, camera hold, save PNG).

---

## 18. Matching the picture

### 18.1 The look record

Read off the picture before building the scene; mark each *observed* or *inferred*.

| Field | Write down |
|---|---|
| Camera | Horizon row as a share of frame height; player's screen position and height as shares; estimated field of view; camera height and distance behind the player |
| Light | Sun direction in screen terms; key-light colour; shadow colour (usually sky-tinted); darkest shadow value |
| Sky and atmosphere | Sky colour at top and horizon; cloud type and coverage; haze colour and the distance at which things fade halfway |
| Palette | 5–7 hexes with their rough share of the screen |
| Depth layers | Foreground, mid-ground, far ground, sky, and the share each takes |
| Identity | The 3–5 things a viewer names after one look, each with screen position and size |
| Surface style | Flat colour, soft gradients, painted texture, outlines, pixel grid; where the sharpest detail and strongest saturation sit |

Camera and light fields become engine settings directly: field of view, camera offset, sun direction, light colours, fog colour and distance.

### 18.2 The capture set

At the picture's resolution and aspect, from its camera, same seed every round (17): the title frame; ~10 s into play; a quarter, half and the end of the route or session; two reachable views picked at random. HUD on, plus a copy with it hidden.

### 18.3 Numbers code can measure

They show *where* the look differs; they can't tell a rebuild from a paste (a paste scores perfectly), so report them beside the pasted-pixel share.

```python
def thumb(path, size=None, w=48):
    im = Image.open(path).convert("RGB")
    size = size or (w, round(w * im.height / im.width))
    return np.asarray(im.resize(size, Image.BOX)).astype(np.float32) / 255.0

def stats(a):
    lum = a @ np.array([0.2126, 0.7152, 0.0722], np.float32)
    mx, mn = a.max(-1), a.min(-1)
    sat = np.where(mx > 0, (mx - mn) / np.maximum(mx, 1e-6), 0)
    return dict(brightness=float(lum.mean()), contrast=float(lum.std()), saturation=float(sat.mean()))

def compare(reference, capture, w=48):
    r = thumb(reference, w=w)
    c = thumb(capture, size=(r.shape[1], r.shape[0]))
    diff = np.sqrt(((r - c) ** 2).sum(-1))
    rows = np.abs(r.mean(1) - c.mean(1)).sum(-1)     # top-to-bottom profile: horizon, sky/ground split
    h, w3 = diff.shape[0] // 3, diff.shape[1] // 3
    ninths = [[float(diff[i*h:(i+1)*h, j*w3:(j+1)*w3].mean()) for j in range(3)] for i in range(3)]
    return dict(ref=stats(r), cap=stats(c), mean_diff=float(diff.mean()),
                worst_row=int(rows.argmax()), ninths=ninths), diff
```

Tolerances, for a capture framed like the picture: brightness within 0.05, contrast within 0.03, saturation within 0.08. Other views hold different content, so there treat the numbers as a warning and compare like with like: sky with sky, foliage with foliage. Start with the worst ninth and the worst row. Save `diff` as a heat map beside the side-by-side.

### 18.4 One round

1. Picture and capture side by side at full size and at ~200 px wide. Score palette, light, silhouette and identity, layout, camera, density and depth from 1 to 5.
2. Name the three biggest differences **by screen area**. A wrong sky, ground colour or horizon (a third of the screen) beats a wrong prop.
3. Change one cause. Recapture the shots it could affect, from the same seed, and the whole set at the end of the pass.
4. Keep the change only if that item's score rose and nothing else fell, play still works, and frame time still passes (20).

### 18.5 Where resemblance is lost

Ask in order; the first "no" by screen area is the next round's one change.

| Ask | Against |
|---|---|
| **Identity:** do the named items get more shapes and detail than the filler, and read in silhouette at thumbnail size? | Identity list |
| **Depth:** does every layer exist, including the far one, and does distance fade into the picture's haze? | Depth and atmosphere |
| **Light:** same sun direction, warm/cool split, shadow colour? | Light fields |
| **Framing:** same field of view, camera height, horizon row? | Camera fields |
| **Surfaces:** painted the way the picture paints them, with sharpness and saturation where it puts them? | Surface style |
| **Route:** does the look hold at every capture point, nothing crowding the camera? | Capture set |
| **Placement:** do repeats vary and group like the picture's, sitting on the ground rather than floating? | The picture |
| **Structure:** does each once-only landmark appear once, in place relative to the view; do ground, road and backdrop move as one world; do creatures move the way they face? | Mid-play capture |

### 18.6 The first impression

The first frame is judged hardest. The title screen is the live scene from the picture's camera, with the title (5) and one prompt over it, and slow ambient motion (clouds, water, foliage, embers). One key, click or tap starts play from there without a cut; ambient sound starts on that input.

---

## 19. Judging a capture

Score every capture set (17) before calling a visual change done. Look at it yourself at play size; script output gives dimensions, alpha and bounds, so open downscaled copies rather than full-size images.

### 19.1 Scores

Six categories, 1–5 each: **hero**, **world**, **UI**, **effects**, **motion** (from strips), **sound** (from the mix render). **Bar to ship:** no category below 3, mean 4 or more, no automatic fail. A sheet or set takes the grade of its **worst unit**, not its average. A still, the animation made from it, and the animation in the running scene are three separate reviews.

### 19.2 Automatic fails

The list is in the Core. Any one rejects the capture whatever its scores.

### 19.3 Low-effort signs

Check every capture against this list. Each hit is a named fix for the next round. An item may stay only where the art direction chose it on purpose.

| Area | Signs |
|---|---|
| **Light** | Unlit or flat-shaded primitives; one light with black shadows; no warm/cool split; no contact shadows under things that stand |
| **Colour** | Pure black or pure white fills; full-saturation primaries outside the palette; every surface the same value; palette drifting from the look record |
| **Surfaces** | One flat colour to the horizon; a visible 3×3 repeat; stretched textures (UVs not in metres); every material the same roughness |
| **Depth** | No far layer, no haze or fog; sky a flat gradient with nothing in it; detail that doesn't fall off with distance |
| **Placement** | Grid-perfect or mirror-symmetric placement; identical repeats at the same rotation and scale; props floating or sinking into the ground; empty play areas with nothing to read |
| **Motion** | Static title screen; idle hero with no breathing; feet sliding; things that pop in or out with no fade or scale; particles that never fade; a camera with no easing |
| **UI and type** | Default engine or system font; UI floating over art with no plate; HUD counters that count nothing; controls never shown; inconsistent corner radii and margins |
| **Feedback** | Effects without sound; inputs without a visible response on the same frame; hits with no pause, flash or reaction |
| **The generic look** | Mood-word art (soft glossy everything); gradients standing in for materials; the same hero pose in every frame |

Grow the list from your own rejects for this project.

### 19.4 Review habits

- **Look before you report.** Open the capture; a script's pass isn't a look.
- **A correction fixes the execution, not the elements.** After a rejection, restate what was rejected in the owner's words and change only that. Everything else stands.
- **A passing check proves only what it measures.** Say what each one doesn't cover.
- **Cohesion beats peaks.** A set at an even level beats a few stunning pieces that don't match. Judge sets laid out together at play size; correct items one by one, not with one blanket transform.
- **Approved art is frozen.** Once approved, only size and placement change. Solve platform constraints in the container (canvas, padding, layout), never in the pixels.
- **Fresh eyes for the hero screen, the title and a restyle of approved art:** a reviewer who didn't make it, at least as capable as the author.

---

## 20. Frame time

Measure the whole route or session, with nothing else running: a smooth start can halve later.

### 20.1 Record every frame

```js
const perf = { dt: [], at: [], last: 0 };
function recordFrame(now, progress) {            // once per frame; progress = 0..1 along the route
  if (perf.last) { perf.dt.push(now - perf.last); perf.at.push(progress); }
  perf.last = now;
}
document.addEventListener("visibilitychange", () => { perf.last = 0; });
window.__perf = () => perf;
```

Other engines: the profiler's per-frame delta, logged with route position.

### 20.2 The run

1. Target hardware with a real GPU, a visible focused window, the player's window size and pixel density (desktop web with no stated device: full HD). A machine with no real GPU doesn't count.
2. Time a blank page first, to learn the machine's own limit.
3. One cold run: time to the first playable frame and hitches in the first seconds.
4. The whole route warmed up with ordinary input: a good run, and a long or bad one if possible.

```python
def summarise(dt, at, budget=16.7, skip=2.0):
    dt, at = np.asarray(dt, float), np.asarray(at, float)
    keep = np.cumsum(dt) > skip * 1000
    dt, at = dt[keep], at[keep]
    tenths = [dt[(at >= i / 10) & (at < (i + 1) / 10 + (i == 9))] for i in range(10)]
    return dict(median=float(np.median(dt)), p95=float(np.percentile(dt, 95)), worst=float(dt.max()),
                over_2x=float((dt > 2 * budget).mean()),
                worst_tenth_p95=max(float(np.percentile(t, 95)) for t in tenths if len(t)))
```

### 20.3 The budget (60 fps default; double for a stated 30 fps)

| Measure | Passes |
|---|---|
| Median | ≤ 16.7 ms, or within 1 ms of a blank page on the same machine (some screens and drivers tick at 17 to 18 ms) |
| 95th percentile | ≤ 21 ms over the whole run **and** in the worst tenth |
| Frames over 33 ms | under 1% |
| Worst hitch | named, with its cause if known |

A 95th percentile near 33 ms means more than one frame in twenty is missed: visible stutter, not a pass.

### 20.4 Fixes, cheapest first

Go to the worst tenth. Read the renderer's numbers there (draw calls, triangles, shadow casters, texture memory; `renderer.info` in three.js) and time logic separately. Try one at a time, re-measuring that tenth after each, then the whole route once when you're done:

1. **Render scale:** cap pixel ratio at 1.5 (1 on integrated graphics), or render lower and upscale.
2. **Draw calls:** instance repeats; merge static geometry per material (13); share materials.
3. **Distance:** cull or simplify far things behind fog; cheap far silhouettes.
4. **Shadows:** one caster light, smaller map, fewer casters, tight area round the player.
5. **Overdraw:** alpha-test instead of blend; fewer stacked transparent layers.
6. **Logic and memory:** no per-frame allocation; pooled objects; no whole-scene searches per frame.
7. **Warm-up:** compile shaders and upload textures before play.

An adaptive governor may step render scale down when the recent p95 exceeds budget and back up when there's room, never above native. Recapture the look (18) after each fix: a fix that costs the look is a trade to report.

### 20.5 Report

Hardware, GPU, renderer, browser or engine version, window size and pixel ratio, route; median, p95, share over 2× budget, worst hitch, worst tenth's p95; which numbers are cold and which warm.

---

## 21. Design skeleton and the first 30 seconds

The brief's nine-line description sets the game. This skeleton adds the fields a check can hold the build to. One or two lines each; every field must later point at something in the build.

### 21.1 Rules

1. **Systems, not values.** "Speed rises with each wave." Numbers live in the tuning file, each with a one-line reason.
2. **Tag every line** *observed*, *owner-specified*, *inferred* or *assumed*.
3. **Play overrules paper.** When play disagrees, change the field, date it, keep the old line struck through.
4. **An empty field beats filler.** A field you can't fill is an open question with your recommended answer.

### 21.2 Template

```markdown
## Design skeleton
Pillars (2-3 that would reject a plausible feature):
Win (a game value):                 Lose (a game value):
What a loss shows about why:        Retry (what resets, what's kept, seconds):
Motivation (1-2) and what feeds it: mastery / progress / discovery / expression / score
Difficulty across a session (rise, rests after peaks):    across sessions:
Main risky choice and what it pays (both visible before choosing):
Events that land in picture + sound + motion together:
Carries over between runs:          Wanted on run two, not run one:
Genre conventions, keep/break + why: controls · camera · HUD · fail and retry
Tunables (names only):
Open questions (each with a recommended answer):
```

- **Pillars** settle arguments; one that rejects nothing ("fun", "polished") is a wish.
- **Motivation** needs a feeder: mastery needs a skill that visibly improves results; progress needs something shown advancing; discovery needs something hidden worth finding; expression needs a choice with no single right answer; score chasing needs a beatable, visible score.
- **Risk and reward:** if the safe option always wins, it isn't a choice.
- **Conventions:** keep by default (they let strangers play without a tutorial). Break one only when a pillar earns it, and teach the break by play in the first minute. Every HUD element must mean something in your rules.
- **One new idea at a time early:** a player beaten by two new things can't tell which beat them.
- **Difficulty and economy are one lever:** a harder stretch drains whatever retries cost. A wall the player can see past is a goal; one they can't is where they quit.

### 21.3 The first-30-seconds check

Run it from a cold launch with the capture harness (17) and the test hook, timestamps from `__dev.state()`, as a first-time player would play: no reading ahead.

| Check | Pass |
|---|---|
| Launch to control | Playing within 5 s of the first input on the title |
| Controls | The genre's usual controls, shown on screen for the first 20 s |
| First input taught by play | The first challenge can only be passed by doing the core action, and is slow or forgiving enough to pass first time |
| First success | A hit, pickup or cleared gap within 30 s, with picture, sound and motion on the same frame |
| First loss | Reachable within ~60 s through the player's own play; its cause visible on screen before it lands and after |
| Retry | Back in control within 2 s of the loss |
| Run two | Something learned on run one changes the result (show two runs) |

Any fail goes first in the next pass.

### 21.4 At done

Walk the skeleton against the build: *claim → what the build does (a value, capture or path) → match / mismatch / untested → who fixes it, build or skeleton*. "Mostly matches" isn't a result. At minimum: a lose state reached through play, the win reachable with normal controls, each motivation fed by something you can point to, every tunable in the tuning file.

---

## 22. Spend, jobs and stop rules

### 22.1 Before the first paid request

1. Read the service's current schema, price, licence and retirement status. Not a remembered one.
2. The owner's yes on the package price (section 2) or a standing cap. Your judgement never counts.
3. One cheap probe at the lowest settings to confirm field names and the answer's shape; it's in the quote.
4. Check the running total plus the whole batch against the cap before each submit.

### 22.2 Per request

1. **Skip what's done:** hash the resolved request (model and version, prompt, settings, input file hashes). An existing output with that hash is not resent.
2. **Write the record the moment the job is accepted**, before waiting: request id, status and result addresses, time.
3. **Poll; never resubmit to check.** A timeout or network error is an unknown outcome: look up the existing job.
4. **"Completed" isn't "succeeded":** check error fields. A 422 names the wrong field; fix the input.
5. **Download at once, in the same session:** results expire, sometimes in minutes. Save the raw file, the request and the full response.
6. **Never auto-resubmit.**

```json
{"t":"2026-12-17T10:02:11Z","asset":"pickups-sheet-1","intent":"12 pickups, read at 48 px","provider":"<name>","model":"<id@version>","requestHash":"9f3c...","inputs":["anchor.png#sha256:ab12..."],"quoteUsd":0.30,"approvedBy":"owner, batch cap $3","requestId":"<id>","statusAt":"<address>","state":"submitted","billedUsd":null}
```

Keys never go in it; signed addresses stay in this local log, never in the build, captures or the final reply. Report spend as billed, pending and remaining. Unused budget is a fine result.

### 22.3 Stop rules

- **At most three attempts per asset**, each with a different, named hypothesis from the trouble table. Then stop, report what you tried and what it cost, and switch route (free, another model, hand-made) or ask.
- **Refuse, don't guess:** a border that isn't the key (7.5); a figure count that isn't 4 (12.2); a failed arm-gap check before paying for a mesh.
- **Reject:** an edit off aspect by more than 2% (4); opacity below 0.98 where it should be solid (7.1); a seam ratio above 1.5 (10.4); lettering that fails read-back twice (5.2); a listening review whose controls fail (15.4).
- **Stuck twice the same way:** stop repeating the change; shrink to the smallest broken case; keep the last good build launchable.

---

## 23. Trouble table

| Symptom | Cause | Fix |
|---|---|---|
| Arms fused to the body in a mesh | Arms too close in the sheet | Wide A-pose; `arm_gap_ok` before paying (12.2) |
| Face can't change expression | Face baked into the texture | Blank face on the sheet; face cells (12.4) |
| Hero looks stiff | No idle, anticipation or reactions | Hero checklist (12.1) |
| Feet slide | Step rate not tied to speed | Planted feet, cadence = speed / stride (12.4) |
| Soft flat band at a tile join | Plain cross-fade | Mix about the mean and rescale (10.2) |
| Blotches repeat across a floor | One broad patch | Flatten; uniform coverage in the prompt; 3×3 preview (10.2, 10.4) |
| Regular pattern smeared at edges | It was cross-faded | Exact counts, joints on the borders, resize only (10.3) |
| Lighting looks inside-out | Normal handedness or colour space | Flip green; data maps linear (10.5) |
| Halo round a cut-out | Edge pixels partly key | Raise `hi`; despill (7.3) |
| Fringe only in the game | Key colour under clear pixels | Spread edges after every resize; premultiplied resize; `exact=True` (7.4) |
| Holes in a cut-out | Item contained the key | Pick a key the art lacks and forbid it; border keying for emblems (7.2, 7.5) |
| Two items as one, or one as two | Items touched, or a thin part stood alone | Fixed cells, wide gaps, gutter and pieces checks (8.2) |
| A name on the wrong item | Numbers shifted after a failure | Failed cells keep their slot; identity review (8.2, 8.3) |
| Misspelt lettering | Long or unquoted text | Quote, spell letter by letter, keep it short; read-back; fall back to code (5) |
| Style drift between assets | Anchor missing or sentence reworded | Attach the anchor; style sentence word for word; never chain (3) |
| Palette ignored | Palette buried late in the prompt | Lead with named hexes and roles |
| Unreadable at play size | Fine detail, weak silhouette | Bolder, simpler shape; contact sheet at play size (9) |
| Generic "AI" look | Mood words, quality slop | Concrete nouns and materials; anchor; low-effort list (4, 19.3) |
| Impossible object | Structure never specified | List parts and how they connect in the prompt; check before judging quality |
| Set looks uneven though each item passes | One scale across different shapes | Adjust items one by one; judge them together at play size |
| Doesn't look like the picture | Camera, horizon, light or palette off | Look record and one round (18) |
| Colours garish or plastic | Base colours too pure, lights too strong, no haze | The look check; fix in its order (Core) |
| Hero looks like a toy of blocks | One primitive per bone, visible joins, stiff cloth | `loft`, hidden joins, posed cloth (12.0) |
| Painted shadow under a sprite or in a texture | The model drew light | Ask for shadowless; crop the dark band; shadows come from the engine |
| Model faces backwards, or is tiny or huge | Forward axis or units | Fix once at import: metres, +Y up (12.3) |
| Frames or states jump | Each was cropped to its own box | One common box (8.4) |
| 3D world looks unfinished | Raw primitives, no bevels, no shade | Kit by script: bevels, area-weighted normals, baked shade (13) |
| Sound starts late or has a long tail | Raw output | Trim and fade (15.2) |
| Sound grates the tenth time | One take, played often | Takes, random pick, jitter, retrigger limit (15.3) |
| Big hits feel thin | No low end | Low thump under the hit (15.1) |
| Click at a loop point | Cut off the beat or level | `loop_seam`; music: `find_loop`; listen to the join (15.2, 16) |
| Capture is blank | WebGL buffer cleared | `preserveDrawingBuffer: true` in dev (17) |

---

## 24. Before you ship

- [ ] No key, token or signed address in the game folder, build, captures or logs.
- [ ] `asset-src/` and `spend.jsonl` are outside the shipped build.
- [ ] Every asset seen or heard in the running game, at play size, in its real scene; no slot still greybox; no unused asset.
- [ ] Art is on its swappable layer: swapping it off and on and replaying the same input plays identically.
- [ ] The look check, the hero gate and the play gate pass (Core). Capture set scored (19): bar met, no automatic fail. First-30-seconds check (21.3) passes.
- [ ] Frame time passes over the whole route (20), with hardware named.
- [ ] Formats the engine reads (WebP, AAC, GLB); data maps linear; sizes capped; large meshes compressed if size matters.
- [ ] Listening pass done or marked open; spend reported as billed, pending and remaining.
- [ ] **Rights (three lines):** every shipped asset has a `records.jsonl` line (source, model or pack, licence, date checked, attribution); the credits list is generated from those lines; nothing shows a real brand, logo, person or another game's characters, and no prompt named one.
- [ ] If phones are a target: touch targets, text size and contrast measured on real captures over the art; nothing in unsafe bands; every aspect ratio you ship to captured.

---

*End of pd-playbook*
