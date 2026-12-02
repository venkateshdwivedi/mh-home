# Design Direction — MH HOME INTERIOR (`एमएच होम इंटीरियर`)

## 1. Three Real Reference URLs
1. https://www.eatmoverest.com/ — hard colour-block section cuts with zero fades and oversized viewport-width typographic statements.
2. https://www.polestar.com/ — disciplined viewport-pinned 3D product configurator with crisp finish swatches.
3. https://www.dezeen.com/ — matter-of-fact architectural project captions stating materials and site stage without marketing fluff.

## 2. Feel (One Sentence)
Walking into a newly fitted Gurugram flat while the sawdust is swept and the warm LED shelf strip is switched on for the first time.

## 3. Typography & Colour Palette
- **Display typeface:** `Epilogue` (weights 700, 800, 900) — geometric grotesk with sharp architectural terminals (unused in any sibling build).
- **Body typeface:** `Commissioner` (weights 400, 500, 600) + `Noto Sans Devanagari` for `एमएच होम इंटीरियर`.
- **Five core hex values** (sampled from MH HOME INTERIOR's own Google Maps owner photos):
  1. `--fluted-oak: #8E6334` (vertical fluted wood slats in `wardrobe.webp`; measured `#916A38` / `#715232`)
  2. `--slate-sky: #4D748A` (deepened from the glossy sky-blue kitchen shutters in `kitchen.webp`; measured `#687987` / `#768692`, darkened for WCAG AA white-text contrast)
  3. `--stone-chalk: #F2EFE9` (quartz countertop & marble floor in `kitchen.webp` and `wardrobe.webp`; measured `#DADADE` / `#D4D7D5`)
  4. `--graphite-wood: #1F1E1C` (dark walnut crockery carcass & matte black handles; measured `#28201E`)
  5. `--warm-led: #D9AD52` (warm LED display strip in `wardrobe.webp`; measured `#D1AA5C`)
- **Supporting shades & surprise colour:**
  - `--ash-laminate: #E2DED6` (soft warm stone-grey from the wardrobe laminate `#A2A09A`)
  - `--deep-slate: #162630` (dark slate-navy stage for the 3D wardrobe build)
  - `--terracotta-box: #9B362C` (**surprise colour**, used ONLY in the Promises/Numbers section, echoing the red appliance box on the kitchen counter)

## 4. Signature Move
A scroll-scrubbed, viewport-pinned 3D build of a **Floor-to-Ceiling Modular Wardrobe & Fluted LED Wall** (`pinType: 'transform'`) that assembles in 5 joinery stages — carcass, fluted wall, shutters, profile handles, and 3000K LED strip — paired with a 4-colour finish picker sampled directly from the client's own photos:
- **Ash Grey Laminate** `#85827E` (measured `#A2A09A` / `#6F6761`)
- **Sky Slate Acrylic** `#6E8FA3` (measured `#768692`)
- **Teak Fluted Oak** `#8E6334` (measured `#916A38`)
- **Smoked Walnut** `#4E3B2E` (measured `#28201E` / `#715232`)

## 5. Background Colour Sequence
1. Hero: `#1F1E1C` (`--graphite-wood`)
2. What they do: `#F2EFE9` (`--stone-chalk`)
3. 3D Build: `#162630` (`--deep-slate`)
4. Projects gallery: `#E2DED6` (`--ash-laminate`)
5. Promises / numbers: `#9B362C` (`--terracotta-box` — surprise colour, nowhere else)
6. Process: `#8E6334` (`--fluted-oak`)
7. Reviews: `#F2EFE9` (`--stone-chalk`)
8. Contact form: `#4D748A` (`--slate-sky`)
9. Footer: `#1F1E1C` (`--graphite-wood`)

## 6. Photo Notes & Labelled Gaps
- **Owner photos used:** 2 of 9 owner-uploaded photos on Google Maps (skipped all customer photos). Both are real site photos (not 3D renders), with no people or watermarks.
  - `img/wardrobe.webp` (`900x1125`): final-fit stage (electrical switchbox wires visible on the fluted wall, keys in lock).
  - `img/kitchen.webp` (`900x1125`): final-fit stage (protective white sheet on chimney hood, red appliance box on counter).
- **Labelled gaps to confirm with the client:**
  - Owner's name, WhatsApp number, Instagram handle, and email for `NOTIFY_EMAIL`.
  - Years in business, warranty terms, typical project turnaround, and free site-visit policy.
  - Hardware/laminate brands used (Hettich, Blum, Merino, Greenlam, etc. — omitted until confirmed).
  - Areas served beyond Sector 9 / Ravi Nagar, Gurugram.
  - Confirm whether "Open 24 hours" on Google Maps means 24/7 phone enquiries or specific showroom/workshop hours.
  - Additional finished photos for the 2 gallery placeholder frames.

