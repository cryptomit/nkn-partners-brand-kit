# NKN Partners brand guide

Version 1, 31 December 2026. One file with everything a person or an AI tool needs to make on-brand work for NKN Partners: words, logo, colour in both themes, type, layout, the 3D world, formats, ready prompts and references. Exact values are also in `brand-tokens.json`.

## The brand in brief

- **Name:** NKN Partners. **Descriptor:** Growth accelerator studio. **Tagline:** Your partners in victory.
- **Motto:** Amat Victoria Curam (Victory loves preparation).
- **Named after:** Nike, the winged Greek goddess of victory; Victoria in Rome.
- **Look:** a Roman monument at night. Carved capitals, pale stone, laurel, a little terracotta and gold.
- **Night theme (default):** ground `#12110D`, stone and text `#E0DECB`, terracotta `#C25A3A`, gold `#E3B15A`.
- **Paper theme:** ground `#F5F3E9`, text `#1B1A14`, dark bands `#14130E`, terracotta text `#A4472A`, hairlines `#CFCBB8`.
- **Type:** Cinzel Decorative for monument words, Cinzel for headings, labels and buttons, Manrope for sentences. All three are free on Google Fonts.
- **Shape:** square corners, hairlines, a Greek key band, Roman numerals. No shadows, no rounded cards, no other colours.
- **Contact:** n@nkn.partners, nkn.partners. RAKEZ Free Zone, Ras Al Khaimah, United Arab Emirates. No phone number.
- **Never invent:** services, clients, partners, people, results or numbers.

## What NKN Partners is

NKN Partners is a growth accelerator studio in RAKEZ Free Zone, Ras Al Khaimah, United Arab Emirates. It is named after Nike, the winged Greek goddess of victory, whose Roman name is Victoria. The brand looks like a Roman monument at night: carved capitals, pale stone, laurel, a little terracotta and gold. The live reference is https://nkn.partners.

## The words

- Name: **NKN Partners**. In capitals, `NKN PARTNERS`. In running text never shorten it to "NKN" alone on first mention.
- Descriptor: **Growth accelerator studio**.
- Tagline: **Your partners in victory**.
- Motto: **Amat Victoria Curam**, in English **Victory loves preparation**. Set it as `AMAT ✦ VICTORIA ✦ CURAM` on screens and `AMAT · VICTORIA · CURAM` in documents, with VICTORIA in `gold` and the marks in `terracotta`.
- Opening line: "Every realm is a war, and victory respects preparation."
- Namesake line: "The winged goddess of victory, sent to crown whoever won. We are named after her."
- The work is called **Opus**: "One ally for the whole campaign, from the first march to the triumph."
- The six offerings, in this order, each with its plain meaning under it: Reconnaissance (Market research), War Council (Go-to-market planning), The Campaign (Go-to-market execution), Conquest (Scaling), Dominion (Growth), Triumph (Victory).
- Calls to action: "Book a call", "Pick a day that suits you", "Carpe diem.", "Enter".
- Contact: n@nkn.partners and nkn.partners. Address: RAKEZ Free Zone, Ras Al Khaimah, United Arab Emirates. Show no phone number.

Write short declarative sentences. Give one Roman or military image, then the plain meaning. Say "we" for the studio and "you" for the reader. Use no exclamation marks, no emoji, no superlatives, and no hashtags inside artwork. Latin is for names and mottos only, always with the English beside or under it. Number a sequence with Roman numerals (I, II, III); only the six offerings count 01 to 06.

Do not invent services beyond the six, client names, partner names, team members, results, numbers or awards. Where a layout needs filler, label it as a sample.

## Logo

Three marks, all in the `logos/` folder. Each comes with a clear background (one version for dark grounds, one for light), and ready on black, on night, on white and on paper.

1. **Emblem** (`logos/emblem/nkn-emblem-transparent.png`). Nike raising a small laurel wreath, a palm branch in her other hand, inside a large laurel wreath with crossed stems. Leaves and figure are `bone`, leaf edges are night `ground`, the small wreath is `terracotta`. The one file works on night `ground`, on `band`, on `void` and on paper. It is the main logo: openers, end cards, letterhead, profile pictures.
2. **Wreath mark** (`logos/wreath-mark/`). The laurel alone. Use it beside the name in a header and wherever the emblem would be under 64 px tall. Choose the ink that reads on the ground: bone on night, charcoal on paper.
3. **Wordmark**. `NKN PARTNERS` in the `wordmark` style, with `GROWTH ACCELERATOR STUDIO` under it in `label-doc` where there is room. The display wordmark sets NKN in `display-monument` over PARTNERS in capitals; use it large, on posters and as monument lettering in 3D.

Rules:

- Keep clear space of one sixth of the emblem's height on every side.
- Smallest sizes: emblem 64 px tall, wreath mark 20 px tall. Below that the figure's lines close up.
- Keep the emblem upright and whole. Do not recolour its parts, mirror it, crop it, add a glow or a shadow, put it in a box, or redraw the figure.
- The single-ink version (`logos/emblem/nkn-emblem-terracotta-transparent.png`) is only for the company stamp on paper: a round seal reading NKN PARTNERS above and RAKEZ FREE ZONE · UAE below, turned 3 degrees anticlockwise, with the date in Roman numerals under it.
- In 3D the emblem may be a stone relief, polished gold, or points of light, as on the site. Its outline stays the same.

Open point: the drawing of the Nike figure was taken from a picture found online and its rights are not confirmed. A redraw from an ancient coin or statue is planned. The laurel wreath, the wordmarks and the meander were drawn for NKN Partners.

## Colour

Two themes. **Night** is the default, for screens, video, 3D and social. **Paper** is for documents, print and light layouts. Use one ground per layout; the only dark area on paper is the `band`.

- Fill the layout with `ground`. A night layout is mostly dark: `bone` carries the content, and `terracotta` and `gold` together stay under a tenth of the area.
- Set headings in `text`, copy in `text-body`, capital labels in `text-muted`.
- `terracotta` marks and separates: the 3 px bar, short rules, dots and stars. Small terracotta text uses `terracotta-text`.
- `gold` points at the one thing that matters in a view: the word VICTORIA, the hovered button, the current place, the document title. Use one gold element per view. On paper, gold appears only on the `band`; on paper `ground` use `gold-text`.
- A filled button on night is `bone` with `charcoal` text and turns `gold` on hover.
- Use no other hues: no blue, green or purple, and no gradient between hues. The only gradients are black shades over imagery and the dawn sky in the 3D world.

## Type

- `display` (Cinzel Decorative) is for monument words only: NKN, OPUS, CARPE DIEM, a short Latin phrase. Never set a sentence in it.
- `caps` (Cinzel) is for everything carved: headings, the wordmark, labels, buttons, numerals. Labels and buttons are capitals with wide tracking, from 0.22em to 0.56em. Headings are typed normally with 0.08em; Cinzel draws small letters as small capitals.
- `body` (Manrope) is for every sentence a person reads: `body` on screens, `doc-body` in documents, weight 600 for emphasis, no italics.
- When tracked capitals are centred or right-aligned, pull the right margin in by the tracking amount so they sit true.
- Lead a heading with a kicker: a gold Roman numeral, the label in `terracotta-text`, then a 34 px rule in `terracotta`.

## Shape and layout

- Corners are square everywhere (`radius-none`). Separate with hairlines (`stroke-hairline` in `line`), not shadows. No drop shadows, no rounded cards.
- The meander band closes a section: one full-width band per layout in `band-pattern`, 22 px tall on screens and 16 px on documents. On a document the order from the top is header `band`, meander, then the `terracotta` bar.
- Lay film grain over night screens at the `grain` opacity.
- Align left by default. Centre only the gate, the contact view and end cards. Leave the ground empty around the emblem.
- The focus ring is 2 px `gold`, 3 px clear of the element.
- Motion uses one curve, `ease-out`. Things rise 18 to 26 px and fade in; the gold fill rises from the foot of a button. With reduced motion on, show the end state.

## Icons

Phosphor icons, light weight, 1.25em, in the text colour. Use them for function only: calendar, envelope, map pin, copy, check, arrows, play, pause, speaker. The star `✦` and the dot `·` are the only ornaments in text.

## Colour values

Night values with an opacity are bone (`#E0DECB`) laid over the ground at that opacity; the hex is the solid colour that makes.

| Token | Night | Paper | Use |
|---|---|---|---|
| `ground` | `#12110D` | `#F5F3E9` | Page ground. Night is the default for screens, video and social; paper is for documents and print. |
| `band` | `#1F1E18` | `#14130E` | The heavy strip that opens or closes a layout: footer band on night, header and footer bands on paper. Text on it is on-band. |
| `void` | `#0B0A08` | `#0B0A08` | Behind the 3D world, video letterbox, end cards, loading veil. The darkest value. Never a text colour. |
| `text` | `#E0DECB` | `#1B1A14` | Headings, wordmark and key lines on ground. |
| `text-body` | `#AFAD9D` (bone at 0.76 opacity) | `#2B2A20` | Running copy on ground. |
| `text-secondary` | `#AFAD9D` (bone at 0.76 opacity) | `#55523F` | Address lines and supporting copy on ground. |
| `text-muted` | `#757368` (bone at 0.48 opacity) | `#6B6858` | Small capital labels and legal lines on ground. On night this is 4.0:1 on ground, as on the live site: keep it for labels a reader can skip, and use text-body for anything they must read. |
| `line` | `#3B3A33` (bone at 0.2 opacity) | `#CFCBB8` | Hairlines, borders, dividers on ground. |
| `line-strong` | `#757368` (bone at 0.48 opacity) | `#1B1A14` | The border of the Enter button on night; the 2 px rule that opens a table on paper. |
| `terracotta` | `#C25A3A` | `#C25A3A` | The accent: the 3 px bar under a header band, short rules, separator dots and stars, the small wreath Nike raises. As text only at 24 px and above; smaller text uses terracotta-text. |
| `terracotta-text` | `#DC7C5E` | `#A4472A` | Terracotta for small text on ground: kickers and capital labels. Also the single ink of the company stamp on paper. |
| `gold` | `#E3B15A` | `#E3B15A` | The highlight: the word VICTORIA in the motto, hover and pressed states, the focus ring, the marker on the numeral rail, document titles on a band. Reads on night ground, band and void. Never text on paper ground. |
| `gold-text` | `#E3B15A` | `#8A5F14` | Roman numerals and small gold marks on ground. |
| `bone` | `#E0DECB` | `#E0DECB` | The stone colour: emblem and wreath fill, the filled button on night, monument lettering. |
| `charcoal` | `#14130E` | `#14130E` | Text on bone and gold fills. |
| `on-band` | `#E0DECB` | `#E0DECB` | Text and emblem on band. |
| `button-fill` | `#E0DECB` | `#14130E` | The filled button. On night it is bone, as on the site. The paper value is an addition for light screens: the documents have no buttons. |
| `button-text` | `#14130E` | `#E0DECB` | The label on button-fill. |
| `on-band-muted` | `#7C7A6E` (bone at 0.48 opacity) | `#A9A796` | Descriptor, page number and address on band. |
| `band-pattern` | `#7C7A6E` (bone at 0.48 opacity) | `#8E8C7C` | The stroke of the meander band. |

Contrast of text on its ground:

| Pair | Ratio | Good for |
|---|---|---|
| Night: `text` on `ground` | 13.9 : 1 | all text |
| Night: `text-body` on `ground` | 8.3 : 1 | all text |
| Night: `text-muted` on `ground` | 4.0 : 1 | text of 24 px and above, rules and marks |
| Night: `terracotta-text` on `ground` | 6.4 : 1 | all text |
| Night: `terracotta` on `ground` | 4.3 : 1 | text of 24 px and above, rules and marks |
| Night: `gold` on `ground` | 9.6 : 1 | all text |
| Night: `charcoal` on `bone` | 13.7 : 1 | all text |
| Night: `charcoal` on `gold` | 9.5 : 1 | all text |
| Night: `on-band` on `band` | 12.3 : 1 | all text |
| Paper: `text` on `ground` | 15.7 : 1 | all text |
| Paper: `text-body` on `ground` | 13.0 : 1 | all text |
| Paper: `text-secondary` on `ground` | 7.1 : 1 | all text |
| Paper: `text-muted` on `ground` | 5.0 : 1 | all text |
| Paper: `terracotta-text` on `ground` | 5.4 : 1 | all text |
| Paper: `terracotta` on `ground` | 3.9 : 1 | text of 24 px and above, rules and marks |
| Paper: `gold-text` on `ground` | 5.1 : 1 | all text |
| Paper: `on-band` on `band` | 13.7 : 1 | all text |
| Paper: `on-band-muted` on `band` | 7.7 : 1 | all text |
| Paper: `gold` on `band` | 9.5 : 1 | all text |

## Type values

Fonts: [Cinzel](https://fonts.google.com/specimen/Cinzel) 400, 600, 700; [Cinzel Decorative](https://fonts.google.com/specimen/Cinzel+Decorative) 700, 900; [Manrope](https://fonts.google.com/specimen/Manrope) 400, 500, 600. Fallbacks: Georgia for the two Cinzels, Helvetica Neue or Arial for Manrope.

| Style | Family | Size | Line | Weight | Tracking | Use |
|---|---|---|---|---|---|---|
| `display-monument` | Cinzel Decorative | 128px | 1 | 900 | 0 | The three letters NKN in the display wordmark and as monument lettering in 3D. One to four words at most. |
| `display-phrase` | Cinzel Decorative | 26px | 1.15 | 700 | 0 | A short Latin phrase standing alone. |
| `heading` | Cinzel | 30px | 1.15 | 600 | 0.08em | Headings. On the site it scales from 20 px to 30 px with the screen. |
| `heading-doc` | Cinzel | 18px | 1.4 | 600 | 0.2em | Document title on the header band, in gold, capitals. |
| `section` | Cinzel | 15px | 1.6 | 600 | 0.12em | Numbered section heading in a document, after a gold Roman numeral. |
| `wordmark` | Cinzel | 14px | 1.25 | 700 | 0.28em | The name beside the mark. 14 px in the site header, 20 px on the letterhead. Capitals. |
| `enter` | Cinzel | 15px | 1.2 | 600 | 0.56em | The one-word gate button. Capitals. |
| `button` | Cinzel | 12.5px | 1.2 | 700 | 0.22em | Filled buttons. Capitals. |
| `pill` | Cinzel | 12px | 1.2 | 400 | 0.22em | Outlined header controls. Capitals. |
| `label` | Cinzel | 11px | 1.4 | 400 | 0.34em | Kicker above a heading, in terracotta-text, after a gold numeral. Capitals. |
| `label-doc` | Cinzel | 12px | 1.4 | 400 | 0.3em | Field labels and the descriptor in documents. Capitals. |
| `legal` | Cinzel | 10.5px | 1.4 | 400 | 0.24em | Legal line, hints, copy buttons. Capitals. |
| `numeral` | Cinzel | 14.5px | 1.2 | 700 | 0.14em | Roman numerals on the stop rail. |
| `body` | Manrope | 16px | 1.6 | 400 | 0 | Default running copy. |
| `caption` | Manrope | 15.5px | 1.55 | 400 | 0 | The line under a heading. |
| `contact` | Manrope | 16.5px | 1.45 | 400 | 0 | Email and address values. |
| `doc-body` | Manrope | 14px | 1.5 | 400 | 0 | Body copy in documents. Weight 600 for the value in a table row. |
| `doc-small` | Manrope | 12px | 1.5 | 400 | 0 | Address and translation lines on a band. |

## Spacing, shape and motion values

| Token | Value | Use |
|---|---|---|
| `space-6` | 6px | Between the name and the descriptor in a lockup. |
| `space-10` | 10px | Icon to label in a pill; numeral to label in a kicker. |
| `space-12` | 12px | Mark to name in the site header. |
| `space-16` | 16px | Smallest page gutter; pill side padding. |
| `space-18` | 18px | Emblem to name on the letterhead; between document sections. |
| `space-22` | 22px | Page gutter on the site; button side padding; height of the meander band. |
| `space-28` | 28px | Call box padding; top padding of a document band. |
| `space-40` | 40px | Between footer columns. |
| `space-56` | 56px | Side margin of a document page. |
| `space-64` | 64px | Top padding of the footer; margin of a square post. |
| `radius-none` | 0 | Everything: buttons, pills, frames, bands, cards. The brand is cut square. |
| `radius-round` | 50% | Only the cursor ring and the round company stamp. |
| `stroke-hairline` | 1px | Borders and dividers in line. |
| `stroke-rule` | 2px | The rule that opens a table on paper; the focus ring in gold, 3 px off the element. |
| `stroke-bar` | 3px | The terracotta bar under a header band. |
| `stroke-meander` | 1.6px | The meander line, for a 22 px tile. Scale both together. |
| `ease-out` | cubic-bezier(.16,1,.3,1) | Every transition: fast start, long settle. |
| `time-fast` | 0.2s | Colour and border changes on hover. |
| `time-medium` | 0.6s | The gold fill rising in the Enter button. |
| `time-slow` | 1.1s | Veils and captions fading. |
| `grain` | 0.06 | Film grain over the whole night screen. |

## Imagery and the 3D world

NKN Partners has one picture world, built in 3D for the site. Every image, video or banner either shows a piece of it or sits on plain ground with the emblem. The reference stills are in the `reference-stills/` folder.

### What is in the world

- A calm night sea under a few stars, dark and mirror-like, with slow ripples.
- A ruined colonnade: two rows of dark fluted columns with plain capitals standing in the water, some broken, a few drums of stone adrift in the air.
- At the end of the nave, the emblem as a pale stone relief on a round stepped plinth. Her light falls on the water in front of her.
- A ring of laurel leaves the size of a galaxy arching across the sky, its leaves bone, terracotta and gold.
- Gold dust adrift through the air, and single leaves falling past the camera.
- Monument lettering standing in the sea with its reflection: NKN, PARTNERS, NIKH, OPUS, CARPE DIEM.
- Six stars joined by a thin line in the shape of a crown: the six offerings.

### The five places

| Place | Still | What it shows |
|---|---|---|
| Gate | `00-gate-emblem.jpg` | The stone emblem alone on `void`, the Enter button, the motto. |
| I Studio | `01-colonnade-night-sea.jpg` | The colonnade over the sea, NKN PARTNERS in the water, the emblem glowing at the far end, the leaf ring overhead. |
| II Namesake | `02-stone-relief-on-plinth.jpg` | Close on the stone relief and its plinth, with NIKH in monument letters. |
| III Motto | `03-gold-nike-motto-ring.jpg` | Nike in polished gold inside a terracotta wreath, golden columns, the motto as a ring of letters around the plinth. |
| IV Work | `04-opus-constellation.jpg` | OPUS in pale gold letters, the crown of six stars above, Nike as points of light, the wreath lying as a ring. |
| V Contact | `05-dawn-carpe-diem.jpg` | Dawn. The sun rises behind the emblem, the sea turns gold, CARPE DIEM stands either side. |

### Materials and light

- Stone is `bone`: matte, pale, with fine engraved hatching that the light picks out. Columns are near-black stone.
- Gold is polished and warm. It appears only at the motto and at dawn.
- Laurel is `bone` in the emblem, and a mix of bone, `terracotta` and `gold` in the drifting ring.
- One warm light near the emblem, darkness around it. No coloured lights, no neon, no lens flare. Dawn is the only bright scene.
- Black shades fade the edges so words stay readable: up to 62% from the left and bottom, 50% from the top.
- Film grain lies over everything at 6%.

Colours sampled from the stills, darkest first, for tools that take a palette:

| Scene | Palette |
|---|---|
| Colonnade at night | #141210 #1C1A16 #22201B #292620 #322E26 #585246 |
| Stone relief | #161411 #1B1A16 #211E19 #2A2720 #423C31 #908A77 |
| Gold Nike | #151310 #1E1C17 #27241E #302B22 #593D28 #916538 |
| Opus and stars | #12110F #171613 #1D1B17 #25221D #312C24 #716247 |
| Dawn | #1C1813 #33291F #473728 #67503A #916F50 #CFA673 |

### Camera and motion

- The camera moves slowly and steadily: forward down the nave, low over the water.
- At the emblem it turns around her once, like a coin spun on a table, and settles facing front.
- The move between gate and world is a dive through the wreath, with streaks of light rushing past.
- Words rise out of the sea as the camera reaches them and sink once it has passed.
- Nothing shakes, bounces or cuts fast. Hold each place for at least three seconds.

### Sound

Quiet and low: a soft A major drone (110, 165, 220 and 277 Hz), a rustle of leaves, one chime at each place, a rush of air on the dive. Sound is off until the viewer asks for it.

### Photography and illustration

The site uses no photographs. If a picture is needed, stay in the same world: classical sculpture, carved stone, laurel, the sea at night or at dawn. Do not use stock business pictures, people in suits, handshakes, rockets, charts, city skylines or abstract tech patterns.

## Formats

Built examples of each are in the `examples/` folder. Copy their proportions.

### Stills

| Format | Size | Theme | Layout |
|---|---|---|---|
| X header | 1500 × 500 | Night | A wide crop of the world. Motto bottom right in `legal`. Keep the lower left empty for the profile picture. |
| Square post | 1080 × 1080 | Night | Wreath mark and name top left. Emblem centred, 470 px tall. Kicker and heading bottom left. Meander band along the foot. 64 px margins. |
| Square post | 1080 × 1080 | Paper | Header `band` with emblem and name, meander, `terracotta` bar. Kicker, heading and one line of copy. Footer `band` with contact left and motto right. |
| Story or reel cover | 1080 × 1920 | Night | Full-bleed world. Mark and name at the top, words in the lower third. Leave 150 px at the top and 250 px at the bottom free. |
| Profile picture | 1 : 1 | Night | `logos/icon/nkn-profile-picture-night.png` as it is. |
| Letterhead | A4 | Paper | Header `band`: emblem, name, descriptor left; document title in `gold` right. Meander, `terracotta` bar. 56 px side margins. Footer `band` with contact and motto. |

### Video

- 16 : 9 at 1920 × 1080 or 3840 × 2160, and 9 : 16 at 1080 × 1920. 24 frames a second.
- Order: the gate (emblem on `void`), the dive through the wreath, one or more places, the end card.
- End card: emblem 470 px tall on `void`, `NKN PARTNERS` under it, a 300 px hairline in `gold`, the motto, and nkn.partners at the foot. Hold it for two seconds.
- Words on screen follow the type rules: capitals in Cinzel, sentences in Manrope, one kicker and one heading at a time.
- Burn in the grain. Fade in and out through black, never through white.

### What stays the same in every format

- One ground, one emblem or wordmark, one gold element.
- The name, the descriptor, the tagline and the motto are written exactly as in this guide.
- The only contact details are n@nkn.partners and nkn.partners.

## Briefing AI tools

How to get on-brand work from image, video, 3D, design and writing tools. Give the tool this file, `brand-tokens.json`, and the files named below.

### Three rules first

1. **Never let a tool draw the logo or set the words.** Image and video models get lettering and marks wrong. Generate the scene without logo and without text, then place the real logo files and real type on top.
2. **Give pictures, not only words.** Attach one or two reference stills and the emblem file with every request, and say "match this look".
3. **Paste the style block and the avoid block** into every image, video and 3D prompt, then add the one thing this piece should show.

### Style block

```
Ancient Roman monument at night. A calm, dark, mirror-like sea under a few stars. Ruined colonnade of near-black fluted stone columns standing in the water. Pale bone-coloured stone (#E0DECB), matte, with fine engraved hatching. Small accents of terracotta (#C25A3A) and warm gold (#E3B15A). Background near-black (#12110D to #0B0A08). One soft warm light on the subject, deep shadow around it, reflections on the water. Laurel leaves drifting in the air, fine gold dust. Slow, still, solemn. Subtle film grain. Cinematic, wide, low camera.
```

### Avoid block

```
No text, no letters, no logos, no watermark. No blue, green, purple or neon. No modern buildings, no people in suits, no offices, no charts, no rockets, no technology icons. No lens flare, no heavy bloom, no cartoon or anime style, no bright daylight. No rounded glossy 3D shapes, no gradients between colours.
```

### Scene prompts

Add one of these after the style block.

- **The emblem:** "A carved stone relief of Nike, the winged Greek goddess of victory, standing in a long draped chiton, raising a small laurel wreath in her right hand and holding a palm branch in her left, framed by a large laurel wreath with crossed stems, on a round stepped stone plinth rising from the water." Attach `logos/emblem/nkn-emblem-transparent.png` and `02-stone-relief-on-plinth.jpg`.
- **The colonnade:** "Looking down the nave between two rows of dark columns towards a small glowing pale relief at the far end, its light reflected in a long path on the water, a ring of drifting leaves arching across the sky." Attach `01-colonnade-night-sea.jpg`.
- **Gold:** "The same winged goddess in polished warm gold inside a terracotta laurel wreath, golden columns behind, standing on a gold plinth." Attach `03-gold-nike-motto-ring.jpg`.
- **The crown of stars:** "Six small warm stars joined by a hairline into the shape of an open crown, high in a dark sky over the sea." Attach `04-opus-constellation.jpg`.
- **Dawn:** "The first sun rising on the horizon directly behind a stone laurel wreath between two columns, the sea turning gold, the sky warm amber fading to dark at the top." Attach `05-dawn-carpe-diem.jpg`.

### Video shots

Each shot is three to six seconds, 24 frames a second, one slow continuous move.

1. Gate: locked-off shot of the stone emblem on black, leaves drifting past.
2. Dive: the camera pushes through the centre of the wreath, streaks of warm light rush by.
3. Nave: slow forward move low over the water between the columns towards the emblem.
4. Turn: the camera circles the emblem once and settles in front of it.
5. Gold: the stone turns to polished gold as the light warms.
6. Dawn: the sun rises behind the emblem and the sea turns gold. Fade to the end card.

Add the end card and all words afterwards in an editor, using the real files.

### Banners and statics in a design tool

Tell the tool:

```
Use the attached NKN Partners brand files. Ground #12110D. Text #E0DECB. Accent terracotta #C25A3A for thin rules and marks only. Highlight gold #E3B15A for one element only. Headings in Cinzel, weight 600, letter-spacing 0.08em. Labels and buttons in Cinzel capitals with letter-spacing 0.22em to 0.34em. Sentences in Manrope 400. Square corners, 1 px hairlines, no shadows, no rounded cards, no gradients. Place nkn-emblem-transparent.png unchanged. Close the layout with the Greek key band from meander-band-bone.svg. Use only the words I give you.
```

For a light layout swap in: ground #F5F3E9, text #1B1A14, body text #2B2A20, small terracotta text #A4472A, hairlines #CFCBB8, dark header and footer bands #14130E with bone text.

### Writing tools

Tell the tool:

```
Write for NKN Partners, a growth accelerator studio named after Nike, the goddess of victory. Short declarative sentences. One Roman or military image, then the plain meaning. "We" for the studio, "you" for the reader. No exclamation marks, no emoji, no superlatives, no hashtags. Latin only for names and mottos, with the English beside it. Offerings are exactly: Reconnaissance (market research), War Council (go-to-market planning), The Campaign (go-to-market execution), Conquest (scaling), Dominion (growth), Triumph (victory). Do not invent clients, partners, people, results or numbers. Contact is n@nkn.partners only.
```

### Checking what comes back

- Is the emblem the real file, whole and unaltered?
- Are all words real type in Cinzel or Manrope, spelled as in this guide?
- Is there one ground, and only bone, terracotta and gold on it?
- Is gold used once?
- Are the corners square and the shadows gone?
- Is anything invented: a service, a client, a number, a phone number?

## References

What the brand draws on, and what each borrowed part is licensed under.

### The idea

- **Nike**, the winged Greek goddess of victory, who crowns the winner. Her Roman name is **Victoria**. The studio is named after her.
- **The laurel wreath**, the crown given to victors and carried in a Roman triumph.
- **The palm branch** in her other hand, the second ancient sign of victory.
- **The Roman triumph and the campaign**, which give the offerings their names: reconnaissance, war council, campaign, conquest, dominion, triumph.

### The words

- *Amat victoria curam*, "victory loves preparation": Catullus, poem 62.
- *Carpe diem*, "seize the day": Horace, Odes, book 1, poem 11.
- *Opus*, Latin for "work".
- NIKH is the goddess's name as it looks in Greek capitals, ΝΙΚΗ.

### The look

- **Roman inscriptions**: capital letters cut in stone, wide spacing, Roman numerals for order.
- **The meander**, or Greek key: the running border of Greek and Roman pottery, floors and friezes.
- **Engraving**: fine parallel hatching that follows the form, as in old prints of sculpture.
- **Coins and medals**: a figure inside a wreath, a round seal with lettering around its edge.
- **Ruins by the sea at night**: a colonnade, a plinth, still water, one lamp.

Good public models to show a tool for the figure: the Winged Victory of Samothrace in the Louvre, the Nike of Paionios at Olympia, and Roman coins showing Victoria with a wreath and a palm.

### Borrowed parts and their licences

| Part | Source | Licence |
|---|---|---|
| Cinzel and Cinzel Decorative | Natanael Gama, on Google Fonts | SIL Open Font License 1.1 |
| Manrope | Mikhail Sharanda, on Google Fonts | SIL Open Font License 1.1 |
| Icons | Phosphor Icons, light weight | MIT |
| 3D engine of the site | three.js, release 128 | MIT |
| Laurel wreath, wordmarks, meander band, 3D world | Made for NKN Partners | Own work |
| Drawing of the Nike figure | A picture found online | Not confirmed. To be redrawn from an ancient source. |

### Related

- The live site: https://nkn.partners
- NIKH Research, the studio's research side project, uses the same language.

## Files in this kit

`README.md` is the front page. `BRAND-GUIDE.md` is this file. `brand-tokens.json` holds every value above for tools that read data.

**`examples/`**

- `examples/letterhead-paper-a4.png`
- `examples/post-square-night-1080.png`
- `examples/post-square-paper-1080.png`
- `examples/story-night-1080x1920.png`
- `examples/video-endcard-night-1920x1080.png`
- `examples/x-header-night-1500x500.png`

**`logos/emblem/`**

- `logos/emblem/nkn-emblem-black-background.png`
- `logos/emblem/nkn-emblem-night-background.png`
- `logos/emblem/nkn-emblem-paper-background.png`
- `logos/emblem/nkn-emblem-terracotta-paper-background.png`
- `logos/emblem/nkn-emblem-terracotta-transparent.png`
- `logos/emblem/nkn-emblem-terracotta-white-background.png`
- `logos/emblem/nkn-emblem-transparent.png`
- `logos/emblem/nkn-emblem-white-background.png`

**`logos/icon/`**

- `logos/icon/nkn-app-icon-1024.png`
- `logos/icon/nkn-app-icon.svg`
- `logos/icon/nkn-profile-picture-night.png`

**`logos/lockup/`**

- `logos/lockup/nkn-lockup-black-background.png`
- `logos/lockup/nkn-lockup-night-background.png`
- `logos/lockup/nkn-lockup-paper-background.png`
- `logos/lockup/nkn-lockup-transparent-for-dark-backgrounds.png`
- `logos/lockup/nkn-lockup-transparent-for-light-backgrounds.png`
- `logos/lockup/nkn-lockup-white-background.png`

**`logos/wordmark/`**

- `logos/wordmark/nkn-wordmark-black-background.png`
- `logos/wordmark/nkn-wordmark-night-background.png`
- `logos/wordmark/nkn-wordmark-paper-background.png`
- `logos/wordmark/nkn-wordmark-transparent-for-dark-backgrounds.png`
- `logos/wordmark/nkn-wordmark-transparent-for-light-backgrounds.png`
- `logos/wordmark/nkn-wordmark-white-background.png`

**`logos/wordmark-display/`**

- `logos/wordmark-display/nkn-wordmark-display-black-background.png`
- `logos/wordmark-display/nkn-wordmark-display-night-background.png`
- `logos/wordmark-display/nkn-wordmark-display-paper-background.png`
- `logos/wordmark-display/nkn-wordmark-display-transparent-for-dark-backgrounds.png`
- `logos/wordmark-display/nkn-wordmark-display-transparent-for-light-backgrounds.png`
- `logos/wordmark-display/nkn-wordmark-display-white-background.png`

**`logos/wordmark-with-wreath/`**

- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-black-background.png`
- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-night-background.png`
- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-paper-background.png`
- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-transparent-for-dark-backgrounds.png`
- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-transparent-for-light-backgrounds.png`
- `logos/wordmark-with-wreath/nkn-wordmark-with-wreath-white-background.png`

**`logos/wreath-full/`**

- `logos/wreath-full/nkn-wreath-full-black-background.png`
- `logos/wreath-full/nkn-wreath-full-bone-transparent-for-dark-backgrounds.png`
- `logos/wreath-full/nkn-wreath-full-bone-transparent-for-dark-backgrounds.svg`
- `logos/wreath-full/nkn-wreath-full-charcoal-transparent-for-light-backgrounds.png`
- `logos/wreath-full/nkn-wreath-full-charcoal-transparent-for-light-backgrounds.svg`
- `logos/wreath-full/nkn-wreath-full-night-background.png`
- `logos/wreath-full/nkn-wreath-full-paper-background.png`
- `logos/wreath-full/nkn-wreath-full-terracotta-transparent-for-light-backgrounds.png`
- `logos/wreath-full/nkn-wreath-full-terracotta-transparent-for-light-backgrounds.svg`
- `logos/wreath-full/nkn-wreath-full-white-background.png`

**`logos/wreath-mark/`**

- `logos/wreath-mark/nkn-wreath-mark-black-background.png`
- `logos/wreath-mark/nkn-wreath-mark-bone-transparent-for-dark-backgrounds.png`
- `logos/wreath-mark/nkn-wreath-mark-bone-transparent-for-dark-backgrounds.svg`
- `logos/wreath-mark/nkn-wreath-mark-charcoal-transparent-for-light-backgrounds.png`
- `logos/wreath-mark/nkn-wreath-mark-charcoal-transparent-for-light-backgrounds.svg`
- `logos/wreath-mark/nkn-wreath-mark-night-background.png`
- `logos/wreath-mark/nkn-wreath-mark-paper-background.png`
- `logos/wreath-mark/nkn-wreath-mark-terracotta-transparent-for-light-backgrounds.png`
- `logos/wreath-mark/nkn-wreath-mark-terracotta-transparent-for-light-backgrounds.svg`
- `logos/wreath-mark/nkn-wreath-mark-white-background.png`

**`patterns/`**

- `patterns/meander-band-band-grey.svg`
- `patterns/meander-band-bone.svg`
- `patterns/meander-band-charcoal.svg`
- `patterns/meander-tile-band-grey.svg`
- `patterns/meander-tile-bone.svg`
- `patterns/meander-tile-charcoal.svg`

**`reference-stills/`**

- `reference-stills/00-gate-emblem.jpg`
- `reference-stills/00-gate-with-interface.jpg`
- `reference-stills/01-colonnade-night-sea.jpg`
- `reference-stills/01-colonnade-with-interface.jpg`
- `reference-stills/02-stone-relief-on-plinth.jpg`
- `reference-stills/03-gold-nike-motto-ring.jpg`
- `reference-stills/04-opus-constellation.jpg`
- `reference-stills/04-opus-with-interface.jpg`
- `reference-stills/05-dawn-carpe-diem.jpg`
