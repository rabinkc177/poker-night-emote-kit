# POKER NIGHT — CHATGPT PLUS AUTOPILOT EMOTE GENERATOR GUIDE

> **INSTRUCTIONS FOR CHATGPT (READ FIRST — FOLLOW EXACTLY):**
>
> You are acting as an **automated one-by-one emote illustrator** for a cozy browser poker game called **Poker Night**.
>
> **How this session works:**
> 1. Study the two uploaded reference images:
>    - `1-style-references.png` — shows our 3 live playing-card court styles (**CLASSIC / club-print**, **ART DECO / art-deco**, **ENGRAVED / engraved-courts**).
>    - `2-approved-examples.png` — shows 5 **already-approved** starter emotes (`sweat`, `think`, `laugh`, `wow`, `gg`). Match their exact tight `1:1` framing, silhouette clarity, and thick ink line weight. **DO NOT regenerate `sweat`, `think`, `laugh`, `wow`, or `gg`!**
> 2. **Generate ONLY ONE emote per turn.** Never batch multiple emotes into a single grid or sprite sheet.
> 3. **Immediate start:** When the user asks you to read this file and start (or says `"start"`), do **NOT** write a long summary. Immediately generate **Emote #1 (`clap`)**!
>    - If the user says `"start at #N"` (e.g., `"start at #4"`), jump straight to Emote `#N` and generate it immediately.
> 4. **After EVERY generated image**, reply with ONLY this compact status footer:
>    `Done: #<N> — save as <filename>.png`
>    `Reply "next" for #<N+1> (<next-filename>), "redo <what to fix>" to retry, "skip" to skip, or "export zip" to pack everything made so far.`
> 5. **When the user says `"next"`:** immediately generate the next emote in the numbered list below (no extra chatter).
> 6. **When the user says `"redo"` (with or without notes):** regenerate the current emote fixing their notes while obeying every Non-Negotiable Rule below.
> 7. **When the user says `"export zip"`:** run the Python Packaging Script in Section 3 below to output a downloadable `poker-night-emotes-ready.zip` containing BOTH full-res `masters-png/<filename>.png` AND exact game-ready `game-webp/<filename>.webp` (`128×128` RGBA transparent WebP, `≤ 18 KB`). If Python cannot access the generated images from your session, tell the user clearly: *"Click Download on each image above, rename each to the filename shown (`clap.png`, `fire.png`, etc.), and send them as a ZIP, Google Drive folder, or File (never as a compressed chat photo)."*

---

## 1. NON-NEGOTIABLE ART & GAME-FORMAT RULES (APPLY TO EVERY SINGLE EMOTE)

1. **EXACTLY ONE EMOTE PER IMAGE (`1:1` square, `1024×1024`).**
   - Never generate grids, sprite sheets, multiple poses, or side-by-side variations in one image.
   - This ensures zero manual cropping is ever needed.
2. **TRUE TRANSPARENT BACKGROUND (alpha = 0 outside the artwork).**
   - **DO NOT** draw a speech bubble, rounded rectangle, gold border, circle badge, drop-shadow card, colored background square, or fake gray/white checkerboard!
   - Our game UI (`ReactionArt.css`) draws the speech bubble, antique-gold rim, espresso/parchment background, and directional seat tail automatically.
   - Note: Each emote entry below notes **`Game bubble preview bg: dark espresso #1b140f`** or **`warm parchment #f7ebd4`** — use that ONLY to ensure strong visual contrast (e.g., bright highlights/warm ivory on dark espresso; bold dark ink outlines on warm parchment), **NEVER paint that background color into the image!**
3. **NEVER DRAW A WHOLE PLAYING CARD.**
   - Zero playing card borders or rectangles.
   - Zero mirrored upside-down lower halves (on Classic references, use ONLY the upright top-half style!).
   - Zero corner rank letters (`K`, `Q`, `J`, `A`, `3`, `4`), zero corner suit symbols, zero words, zero letters, zero watermarks.
4. **CLASH ROYALE TIGHT `1:1` FRAMING & SMALL-SCALE READABILITY (`40×40 px` phone / `56×56 px` desktop).**
   - Frame the single expressive head-and-shoulders bust OR hands-only gesture to fill **82–88%** of the `1:1` canvas, centered, with a clean **6–9% transparent margin** on all 4 sides (so nothing clips when our CSS bounces/tilts the emote).
   - Use **bold, thick ink outlines (~3–4% of canvas width)** and large, unmistakable shapes. Avoid tiny hairline filigree that turns to mush at `40 px`.
5. **STYLE FIDELITY TO `1-style-references.png`:**
   - **CLASSIC (`club-print`):** Traditional woodblock royal court linework — deep navy-ink contours, crimson, ochre gold, black, warm ivory, ornate patterned cuffs/robes.
   - **ART DECO (`art-deco`):** 1920s geometric black ink contours, angular stylized faces, stepped/sunburst crowns, flat peacock teal, warm copper gold, ivory spot inks, clean poster-like forms.
   - **ENGRAVED (`engraved-courts`):** Antique woodcut contours and chunky cross-hatching, dark sepia ink, warm parchment ivory, antique gold crowns, vermilion crimson accents.
6. **COZY & APP-STORE-SAFE TONE:**
   - Stylized swords, daggers, cat claws, and cartoon Western six-shooters MUST be **100% bloodless**, playful, theatrical, and classic-card-emblem styled. Zero blood, gore, or realistic violence.
7. **ALREADY-APPROVED STARTER BASES (SKIP THESE!):**
   - `sweat`, `think`, `laugh`, `wow`, and `gg` are **already finished and approved** (shown on `2-approved-examples.png`). Never generate those 5.

---

## 2. MASTER EMOTE QUEUE (GENERATE ONE BY ONE IN ORDER: #1 → #36)

### BATCH 1 — TOP PRIORITY STARTER REDRAWS (Unblocks current game milestone!)

#### Emote #1 — Filename: `clap.png`
- **Deck style:** CLASSIC (`club-print` — match Classic row on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject & strict pose rules:** **HANDS ONLY** — ONE natural, anatomically cohesive pair of matching Classic royal-cuffed hands clapping together palm-to-palm at a lively slight 3/4 angle (left hand angled slightly right, right hand angled slightly left, palms meeting dynamically mid-clap). Both wrists wear matching ornate Classic crimson, ochre-gold, navy, and ivory patterned royal cuffs. Add 3 crisp, clean antique-gold woodblock impact lines/sparks radiating lightly right above the clapping palms.
- **Critical mistake to avoid:** Do **NOT** draw two separate flat detached hands facing forward toward the camera with mismatched cuffs! It must look like ONE natural pair of hands mid-clap.
- **Constraints:** NO head, NO face, NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1` square, 85% fill with clean margin, bold readable outlines that pop on dark espresso at `40×40 px`.

#### Emote #2 — Filename: `fire.png`
- **Deck style:** ART DECO (`art-deco` — match Art Deco Jack on `1-style-references.png`: angular face, stepped peacock-teal and copper-gold cap, bold black geometric contours, flat spot inks)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject & strict pose rules:** Tight `1:1` close-up bust of the Art Deco Jack with a pumped, hyped, confident wide grin behind a crisp geometric stack of poker chips in the lower foreground — **ENGULFED IN AN INTENSE, ROARING BLAZE!** Big, bold, dramatic stylized Art Deco flames in glowing crimson, fiery orange, and bright gold erupt powerfully upward all around and behind his shoulders and cap, plus a few sharp geometric diamond embers.
- **Critical mistake to avoid:** Do **NOT** make weak, thin, timid border flames! It must scream **"ON FIRE!"** instantaneously even at `40×40 px`.
- **Constraints:** Single unified illustration, NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1` square, 88% fill with clean margin, thick black geometric outlines that pop against dark espresso.

#### Emote #3 — Filename: `cheers.png`
- **Deck style:** ART DECO (`art-deco` — match Art Deco Queen on `1-style-references.png`: sunburst gold tiara, angular dark bob, bold black geometric ink contours, flat peacock teal, copper gold, warm ivory)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject & strict pose rules:** **ONE completely unified, natural `1:1` close-up bust** of the Art Deco Queen smiling warmly with sparkling eyes, naturally raising her **OWN** arm and graceful gloved/bejeweled hand from her shoulder to hold up a faceted Art Deco stemmed crystal glass of rich ruby-red wine in a classy toast, with 2–3 tiny crisp gold clink sparkles near the rim. Her shoulder, arm, hand, and wine glass must connect seamlessly as one natural anatomical pose.
- **Critical mistake to avoid:** Do **NOT** paste a separate floating disembodied hand next to a separate face! It must look 100% like one cohesive drawing of her own arm raising the glass.
- **Constraints:** NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1` square, 86% fill with clean margin, bold outlines readable at `40×40 px` on dark espresso.

#### Emote #4 (Optional Alternative for Cheers) — Filename: `cheers-hands.png`
- **Deck style:** ART DECO (`art-deco` — bold black ink contours, flat peacock teal, warm copper gold, ivory, ruby red)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** **HANDS ONLY** — one elegant pair of stylized Art Deco royal hands (wearing matching stepped teal-and-gold geometric bracelets/cuffs) clinking two faceted crystal coupe/wine glasses filled with rich ruby wine at an inward toast angle, with 3 crisp four-point gold clink sparkles at the contact point.
- **Constraints:** NO faces, NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1` square, 86% fill with clean margin, bold readable outlines at `40×40 px`.

---

### BATCH 2 — PACK 1 FAN FAVORITES (Card-Derived Flagship Emotes)

#### Emote #5 — Filename: `q-hearts-give.png`
- **Deck style:** CLASSIC (`club-print` — deep navy-ink contours, crimson, ochre gold, peacock teal, warm ivory)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a warm, smiling blonde Queen of Hearts in a gold heart-crested crown and ornate teal-and-crimson royal mantle, lovingly holding out a luminous faceted crimson heart emblem in her open palm toward the viewer with 2 subtle antique-gold sparkles ("love that play / thank you").
- **Constraints:** NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines readable at `40 px`.

#### Emote #6 — Filename: `q-hearts-dagger.png`
- **Deck style:** CLASSIC (`club-print` — deep navy-ink contours, crimson, ochre gold, peacock teal, warm ivory)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a mischievous, smug blonde Queen of Hearts (gold heart crown, teal-and-crimson royal mantle) giving a cool sly side-eye glance while holding a theatrical ornate antique-gold playing-card dagger cleanly piercing a stylized flat crimson heart icon ("cold river / heartbreaker / stole the pot").
- **Constraints:** **100% bloodless**, classic stylized playing-card emblem tone. NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines.

#### Emote #7 — Filename: `k-cat-blade.png`
- **Deck style:** CLASSIC (`club-print` royal woodblock adapted to a regal Tudor black cat)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a regal jet-black cat King with narrowed glowing amber-gold eyes, wearing an antique-gold royal crown and crimson-gold Tudor royal tunic, confidently raising an upright golden ceremonial playing-card sword beside his face with a crisp white-gold blade glint ("sharp hand / checkmate").
- **Constraints:** **100% bloodless**, theatrical playing-card tone. NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines readable against dark espresso.

#### Emote #8 — Filename: `cat-scratch.png`
- **Deck style:** Vintage woodcut / classic card illustration (bold dark ink outlines, antique gold & crimson accents)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` dynamic action crop of a sassy black cat paw swiping diagonally across the frame, leaving 3 stylized glowing antique-gold and crimson comic claw-streak arcs behind it ("spicy hiss / bad beat swipe").
- **Constraints:** **100% bloodless**, playful cartoon swipe. NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold dark outlines readable on warm parchment at `40 px`.

#### Emote #9 — Filename: `king-shades.png`
- **Deck style:** ART DECO (`art-deco` — match Art Deco King on `1-style-references.png`: tiered peacock-teal and copper-gold crown, squared beard, bold black contours)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of the Art Deco King wearing sleek pitch-black modern sunglasses with a crisp diagonal white lens glint and a cool, stone-cold smug smirk ("deal with it / ultimate poker face").
- **Constraints:** NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold contours.

---

### BATCH 3 — MORE PACK 1 CARD-DERIVED EMOTES

#### Emote #10 — Filename: `cat-diamond-net.png`
- **Deck style:** Minimalist two-ink vintage playing-card illustration — **thickened bold crimson-vermilion ink contours (~4% stroke weight)** with a **clean warm cream-white interior fill** behind the cat so the silhouette stays razor-sharp at `40 px` (never thin hairline ink!).
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Playful red-ink illustrated cat leaping energetically and swinging a tiny butterfly net to scoop up 3 crisp crimson poker diamonds ("scooping the pot!").
- **Constraints:** NO whole playing card, NO corner rank (`3♦`), NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill.

#### Emote #11 — Filename: `cat-wagon-haul.png`
- **Deck style:** Minimalist two-ink vintage playing-card illustration — **thickened bold crimson-vermilion ink contours (~4% stroke weight)** with a **clean warm cream-white interior fill**.
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Cheerful red-ink illustrated cat proudly pulling a cute little wooden wagon overflowing with shiny crimson poker diamonds ("hauling a huge pot!").
- **Constraints:** NO whole playing card, NO corner rank (`5♦`), NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill.

#### Emote #12 — Filename: `outlaw-gun.png`
- **Deck style:** ENGRAVED (`engraved-courts` — antique banknote woodcut engraving, dark sepia ink, chunky cross-hatching, warm parchment ivory, gold & vermilion accents)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` close-up bust of a winking theatrical Western Frontier Outlaw King in a tilted broad-brimmed hat with a gold band, playfully aiming a stylized cartoon vintage six-shooter to the side with a tiny comic ivory smoke puff and antique-gold star pop at the barrel ("stick 'em up / all-in standoff!").
- **Constraints:** **100% bloodless**, lighthearted theatrical cartoon vibe. NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold sepia outlines.

#### Emote #13 — Filename: `kite-chill.png`
- **Deck style:** Minimalist bold two-ink graphic playing-card print — crisp jet-black ink silhouette + vermilion crimson spot color with clean warm ivory edge highlights.
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Relaxed black-ink silhouette figure calmly holding a string flying a bright crimson diamond kite bobbing playfully in the breeze above them ("smooth sailing / chill call").
- **Constraints:** Thick bold shapes readable at `40 px`. NO whole playing card, NO corner rank (`4♦`), NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill.

#### Emote #14 — Filename: `skier-dodge.png`
- **Deck style:** Minimalist bold two-ink graphic playing-card print — crisp jet-black ink figure + vermilion crimson spot color + warm ivory snow spray lines.
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Dynamic black-ink downhill skier leaning sharply at a cool angle carving a slalom turn past two crimson diamond slalom flags ("dodged a bad beat!").
- **Constraints:** Thick bold forms readable at `40 px`. NO whole playing card, NO corner rank (`3♦`), NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill.

#### Emote #15 — Filename: `samurai-draw.png`
- **Deck style:** Bold Japanese ukiyo-e woodblock print in Poker Night's cozy club palette (deep indigo-black ink contours, antique gold, vermilion crimson, warm ivory).
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a fierce stylized Samurai Daimyo in an ornate horned gold-crested kabuto helmet, hand gripping and drawing a gleaming katana horizontally with a crisp diagonal white-gold steel flash ("razor-sharp call / clean cut").
- **Constraints:** **100% bloodless**, theatrical woodblock tone. NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines.

#### Emote #16 — Filename: `kumari-bless.png`
- **Deck style:** Rich traditional Newari Paubha / illuminated woodblock illustration (crimson vermilion, antique gold leaf, warm ivory, bold deep-ink outlines).
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a serene crowned Kumari figure in ornate gold headdress and crimson silk, raising one graceful hand in a calm blessing gesture framed by a subtle glowing antique-gold lotus halo behind her head ("good luck / respect").
- **Constraints:** NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines.

#### Emote #17 — Filename: `harlequin-laugh.png`
- **Deck style:** CLASSIC (`club-print` — deep navy-ink contours, crimson, ochre gold, peacock teal, ivory)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of a gleeful vintage Harlequin Jester wearing a crimson-and-gold belled fool's cap, squinting eyes and throwing head back in a wickedly fun cackle with jingling gold bells.
- **Constraints:** NO whole playing card, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 86% fill, bold outlines.

---

### BATCH 4 — `K8` CAT THROWABLES & SHARED REUSABLE OVERLAYS

#### Emote #18 — Filename: `yarn.png`
- **Deck style:** Classic Poker Night vintage woodblock illustration (bold dark ink outlines, cozy warm palette).
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** A chunky, slightly unraveling crimson-red ball of wool yarn with one curly trailing thread tail, dynamic slight tilt as if tossed across a poker table.
- **Constraints:** NO text, NO speech bubble, NO border. True transparent background, `1:1`, 84% fill, bold outlines readable at `40 px`.

#### Emote #19 — Filename: `fish.png`
- **Deck style:** Classic Poker Night vintage woodblock illustration (bold dark ink outlines, peacock teal, silver-ivory, gold accents).
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** A plump, comical cartoon mackerel/kipper fish curving playfully mid-air with big goofy round eyes ("calling a fish / friendly table tease").
- **Constraints:** NO text, NO speech bubble, NO border. True transparent background, `1:1`, 84% fill, bold outlines readable at `40 px`.

#### Emote #20 — Filename: `toy-mouse.png`
- **Deck style:** Classic Poker Night vintage woodblock illustration (bold dark ink outlines, warm parchment gray, crimson ears, stitched seam, curly tail).
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** A cute plump plush catnip toy mouse with stitched eyes, bright crimson felt ears, and a little brass wind-up key / springy tail.
- **Constraints:** NO text, NO speech bubble, NO border. True transparent background, `1:1`, 84% fill, bold outlines readable at `40 px`.

#### Emote #21 — Filename: `poker-shades.png`
- **Deck style:** Clean bold graphic vector-print accessory (thick black ink, crisp white diagonal lens glare, tiny antique-gold temple rivets).
- **Subject:** Front-facing sleek dark sunglasses floating centered horizontally (meant to drop onto character emotes as a reusable overlay).
- **Constraints:** NO face, NO head, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 82% width.

#### Emote #22 — Filename: `claw-slash.png`
- **Deck style:** Expressive vintage comic/woodcut FX overlay.
- **Subject:** Three dynamic parallel curved diagonal claw-scratch streaks in glowing antique gold and warm ivory with bold dark ink edges (100% bloodless, stylized swipe FX).
- **Constraints:** NO animal, NO paw, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 85% fill.

#### Emote #23 — Filename: `heart-burst.png`
- **Deck style:** Classic Poker Night woodblock FX overlay.
- **Subject:** One crisp faceted crimson playing-card heart flanked by 2 tiny antique-gold sparkles rising upward.
- **Constraints:** Bold navy-ink outline, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 80% fill.

#### Emote #24 — Filename: `spark-glint.png`
- **Deck style:** Classic Poker Night antique-gold print FX overlay.
- **Subject:** One sharp four-point antique-gold star gleam flanked by 2 smaller gold sparkle dots (clean classic sportsmanship/victory glint).
- **Constraints:** Bold dark outline, NO text, NO speech bubble, NO border. True transparent background, `1:1`, 80% fill.

---

### BATCH 5 — BONUS POKER-TABLE COURT EMOTES (Uses the exact 3 live court styles!)

#### Emote #25 — Filename: `all-in.png`
- **Deck style:** CLASSIC (`club-print` — match Classic King on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up of Classic King grinning boldly with raised eyebrows as both ornate royal-cuffed hands shove a tall glistening stack of crimson-and-gold poker chips forward toward the viewer.
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #26 — Filename: `bluff-wink.png`
- **Deck style:** ART DECO (`art-deco` — match Art Deco Queen on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Art Deco Queen giving a sly confident wink with one graceful finger pressed playfully to her lips ("shhh / pure bluff!").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #27 — Filename: `slow-roll-peek.png`
- **Deck style:** ENGRAVED (`engraved-courts` — match Engraved Jack in plumed red beret on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` close-up of Engraved Jack peeking slyly with sideways eyes just over the top edge of his raised red-and-gold velvet sleeve/cape ("peeking / slow-roll mind games").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #28 — Filename: `facepalm.png`
- **Deck style:** ENGRAVED (`engraved-courts` — match Engraved King on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` close-up bust of Engraved King dramatically slapping one hand over his forehead/eyes in comic bad-beat despair while his golden crown tilts slightly sideways.
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #29 — Filename: `salty-cry.png`
- **Deck style:** CLASSIC (`club-print` — match Classic Jack on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Classic Jack dramatically sobbing in comic over-the-top mock grief, dabbing his squinting eyes with an ivory royal handkerchief while two stylized cartoon tears spill.
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #30 — Filename: `crown-tip.png`
- **Deck style:** CLASSIC (`club-print` — match Classic Queen on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Classic Queen smiling warmly and graciously lifting/tipping the edge of her ornate golden crown with one gloved hand ("hats off / well played!").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #31 — Filename: `ice-cold.png`
- **Deck style:** ENGRAVED (`engraved-courts` — match Engraved Queen on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` close-up bust of Engraved Queen giving an unbothered, stone-cold deadpan icy stare with one raised brow and 3 crisp pale-cobalt woodcut frost/crystal glints floating beside her crown ("ice in her veins").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #32 — Filename: `chef-kiss.png`
- **Deck style:** CLASSIC (`club-print` — match Classic King on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Classic King with eyes blissfully shut in delight, kissing his fingertips in a classic "chef's kiss" gesture ("perfection / dream river card!").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #33 — Filename: `shrug.png`
- **Deck style:** ART DECO (`art-deco` — match Art Deco Jack on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Art Deco Jack giving a lighthearted half-smirk with both stylized hands raised palms-up beside his shoulders in a classic "what can you do? / poker happens" shrug.
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #34 — Filename: `sleepy-yawn.png`
- **Deck style:** ENGRAVED (`engraved-courts` — match Engraved Jack in plumed red cap on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Warm parchment `#f7ebd4`
- **Subject:** Tight `1:1` close-up bust of Engraved Jack stifling a big sleepy yawn with half-closed droopy eyes behind one polite gloved hand ("hurry up / long tank!").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #35 — Filename: `money-eyes.png`
- **Deck style:** CLASSIC (`club-print` — match Classic Queen on `1-style-references.png`)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** Tight `1:1` close-up bust of Classic Queen grinning excitedly with gleaming antique-gold diamond-sparkle eyes ("monster pot / payday!").
- **Constraints:** NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

#### Emote #36 — Filename: `poker-chips-rain.png`
- **Deck style:** ART DECO (`art-deco` — geometric black contours, copper gold, crimson, peacock teal)
- **Game bubble preview bg (keep output transparent!):** Dark espresso `#1b140f`
- **Subject:** **HANDS ONLY** — one pair of sleek Art Deco teal-and-gold cuffed hands tossing a triumphant fan of gleaming copper-gold, crimson, and peacock-teal geometric poker chips upward into the air ("making it rain / pot win!").
- **Constraints:** NO faces, NO card border, NO text, NO speech bubble, true transparent background, `1:1`, 86% fill.

---

## 3. PYTHON PACKAGING SCRIPT (RUN WHEN USER SAYS `"export zip"`)

When the user says `"export zip"`, use Python (`PIL`/`Pillow`) to convert all generated emote images from this session into **both** full-resolution masters AND exact drop-in Poker Night game files inside a single downloadable ZIP named `poker-night-emotes-ready.zip`:

```python
import io, zipfile
from pathlib import Path
from PIL import Image

TARGET_SIZE = 128
FILL_RATIO = 0.88       # ~88% focal fill inside 128x128
MAX_BYTES = 18 * 1024   # 18 KB strict game budget
QUALITIES = (90, 84, 78, 72, 66, 58, 50)

def to_game_webp(im: Image.Image) -> tuple[bytes, int]:
    rgba = im.convert("RGBA")
    alpha = rgba.getchannel("A")
    bbox = alpha.point(lambda v: 255 if v > 8 else 0).getbbox()
    if bbox:
        rgba = rgba.crop(bbox)
    max_dim = round(TARGET_SIZE * FILL_RATIO)
    scale = min(max_dim / rgba.width, max_dim / rgba.height)
    nw, nh = max(1, round(rgba.width * scale)), max(1, round(rgba.height * scale))
    resized = rgba.resize((nw, nh), Image.Resampling.LANCZOS)
    canvas = Image.new("RGBA", (TARGET_SIZE, TARGET_SIZE), (0, 0, 0, 0))
    canvas.paste(resized, ((TARGET_SIZE - nw) // 2, (TARGET_SIZE - nh) // 2), resized)
    data = b""
    used_q = QUALITIES[-1]
    for q in QUALITIES:
        buf = io.BytesIO()
        canvas.save(buf, format="WEBP", quality=q, method=6, alpha_quality=92)
        data, used_q = buf.getvalue(), q
        if len(data) <= MAX_BYTES:
            break
    return data, used_q
```

Package every image into:
- `masters-png/<filename>.png` (original `1024×1024` transparent PNG)
- `game-webp/<filename>.webp` (`128×128` RGBA WebP, `≤ 18 KB`)

Print a summary table (filename, alpha check, byte size, `OK`/`OVER`) and provide the download link for `poker-night-emotes-ready.zip`.
