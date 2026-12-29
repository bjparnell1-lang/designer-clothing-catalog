# Catalog Workflow — Agent Takeover Playbook

This file is the operating manual for the agent who takes over this
catalog from here. It tells you exactly what Robert sends, what to do
with it, and how to file it — so the work comes out the same way it did
before. The website builder reads `README.md`; this file is for the
agent doing the sourcing and filing. Last updated: 2026-11-14.

Architecture: this repo holds instructions and status only. All links
and IDs live in Google Workspace (Drive folders and Sheets) — never
copy them here. Find every file, folder, and sheet by name.

## Shareable clean copy — Balenciaga (2026-11-14)

Robert sometimes has someone look at the Drive, and the working folders
must not show supplier store names or DHGate numbering headers. For
Balenciaga there is a separate shareable copy: a top-level Drive folder
named `Balenciaga` (My Drive root, NOT inside `designer clothing`). It
is a copy of `designer clothing > hoodies > Balenciaga` with the same
structure, except:

- Store folders use code names, never the real store: casualyn =
  Pebble, damai2023 = Meadow, hzqsq901208 = Summit, xiaobaie =
  Glacier.
- Pictures that show the numbering at the top (a DHGate screenshot
  header like `Color (9/100)`) are NOT copied. The two such pictures
  in the working copy are the `DO-NOT-USE-SUPPLIER-REFERENCE-*.png`
  files — leave them in the working copy only.
- Nothing in the working copy is moved, renamed, or deleted to make
  the shareable copy — it is a copy, the originals stay as they are.
- If Robert asks for the same treatment for another brand, build that
  brand's clean copy the same way and record its location here.

## Work queue — where your assignments come from

Robert speaks new items to Muse (voice) while away from the app.
Muse logs each one as a row in the **"Designer Catalog - Sourcing
Queue"** sheet — that sheet is your assignment list. Do not wait to be
told in chat; check the sheet.

- **Sheet:** "Designer Catalog - Sourcing Queue", inside the
  `designer clothing` Drive folder. You are integrated with Sheets —
  open it by name; no link needed.
- **Columns A–L:** Queue # | Date added | Store name | Numbering |
  Color identifier | DHGate source link | Category | Brand | Photo
  reference link | Status | Agent result — Drive folder + photo
  files | Notes.
- **How to work it:**
  1. Take the oldest row with Status = "Queued". Change it to
     "In progress" before you start.
  2. Work it exactly per Steps 1–6 below. Store + numbering are
     given. The color identifier is given when Robert knows it — if
     it is blank, derive it from DHGate (Step 1 verification: match
     the numbering, click a size, the color shows) and fill it in.
     The DHGate link is given when known — blank means it is the
     same as the previous item from that store. The photo reference
     link is given when Robert has one. Read the whole row, including
     Notes, before you start — Notes carries everything Robert said
     about this item (which other queue items it shares one listing
     with, any public-facing color he stated, how many photos to
     use, where the pictures go). That is your complete brief; never
     work from the numbering alone.
  3. When it is filed everywhere (Drive photos + tracker row +
     catalog entries), set Status = "Done" and fill in "Agent
     result" with the Drive folder path and the photo file names.
  4. If you are blocked (photo cannot be found, link missing), set
     Status = "Blocked" and say what you need in Notes — do not
     leave it as "Queued".
- The tracker sheet ("Designer Catalog - Product Cross-Reference") is
  the record of FINISHED items. The queue sheet is the record of
  items TO DO. An item moves from the queue to the tracker when it is
  done — it lives in both places, in different states.
- **Examples in this file:** when a rule names a numbering (7/100,
  11/100, 12/100), it means these queue rows — Q-001 (7/100,
  damai2023, source Gold, public Black), Q-002 (11/100, public
  White), Q-003 (12/100, public Black). Q-002 and Q-003 are the same
  item, one website listing. Once an item is done, its record is in
  the tracker sheet under its source label.
- If you cannot read or write this sheet, say so plainly and work
  from the rows Robert pastes to you instead; do not claim a status
  you did not set.

## Pending Pictures — where Robert's screenshots wait

The **"Pending Pictures"** Drive folder (inside the `designer clothing`
folder) holds Robert's DHGate screenshots while they wait for you to
reverse-image-search them. Structure mirrors the catalog:
`Pending Pictures` → `<store>` → `<brand>` → `<category>` (e.g.
`Pending Pictures > dawnsong35 > Louis Vuitton > sweatshirts`).
Screenshots are cropped to product-only before filing — no app UI,
headers, or "Find Similar" buttons.

**File-name format (standing rule, set 2026-11-10):**
`<number>.<total><brand>.png` — the numbering with a dot instead of
the slash, then the brand name lowercase with no spaces, then `.png`.
Examples: `11.100balenciaga.png`, `1.7louisvuitton.png`. Keep this
format for every file in Pending Pictures.

## What Robert sends (a "drop")

Robert drops items in the "D H Gate" chat, usually as screenshots plus
links. A normal drop has:

1. **Screenshots of the DHGate listing** — the product page, the color
   grid, sometimes the store/reviews page.
2. **A DHGate share link** — this is the **ordering source**. It
   resolves to a DHGate item page. Record the share link as the
   item's `source_link` in the tracker sheet (it lives there, not
   in this repo).
3. **A photo link** (Reversible, Grailed, Editorialist, Saks, StockX…)
   — this is **only** where the real photo lives. It is NOT a source
   and must NEVER be used to order. It also supplies the public-facing
   product name/description.
4. **Sometimes the real photo itself**, sent as an attachment, with a
   note like "Fourth is real pic to be used". Use it directly — no
   reverse search needed — after verifying the brand name is spelled
   out in full.

**If he gives no different DHGate link, it is the SAME DHGate link and
store as the previous item.** Do not ask — carry it forward.

**Screenshot numbering rule:** sometimes the photo comes from a
screenshot, not a link. Then he gives a number = the attachment's
position in the order he attached them (left to right as he sees them).
You receive them in the same left-to-right order. Example: "the photos
I want you to use is 3 and 4" means the 3rd and 4th attachments.

**Photo count per item (global rule, set 2026-11-09): 3 photos per
product at least** — front, back, and one more angle. If a source has
different angles of the garment, include them only if they are not
redundant or repetitive. If you cannot get 3 photos, 2 is fine. If you
cannot get 2, 1 is fine. His per-item instruction overrides this
("use all photos" for LightPink 41/100, "use the first 3 photos" for
Black 11/81).

## Step 1 — Read the drop: store, color, numbering

Read these **from the screenshots**. He will not tell you — you read
them from the pics.

- **Store name** — the DHGate store shown on the store/reviews page
  (e.g. `hzqsq901208`, `damai2023`, `xiaobaie`). The folder directly
  under each brand folder IS the store name. **Exception (2026-11-14):
  the four Balenciaga (hoodies) store folders were renamed to code
  names so people browsing Drive cannot tell the supplier:
  `casualyn` = `Pebble`, `damai2023` = `Meadow`, `hzqsq901208` =
  `Summit`, `xiaobaie` = `Glacier`. The `store` field still carries the
  real store name; use it with this mapping. Do not re-create folders
  under the real store names. New stores still file under their real
  store name unless Robert says otherwise.**
- **Color identifier** — the color word (e.g. `Black`, `LightPink`).
  The store's color word often does NOT describe the garment (the
  "Green 12/100" garment is black). File under his label exactly as
  given, flag the mismatch, never rename.
- **Numbering** — the item's position within the store's listing,
  written `N/total` (e.g. `10/29` = option 10 of 29, `41/100` =
  item 41 of 100). The source label is color identifier + numbering:
  `LightPink 41/100` = `LightPink` + `41/100`.
- **Store quirks (confirmed):**
  - `hzqsq901208`: the DHGate color names lag the option position by
    2 — "Colour 8" is option 10 of 29. Numbering uses the POSITION,
    so this item is `Black 10/29`. For future items from this store:
    numbering = option position, DHGate color name = position minus 2.
  - `damai2023`: labels are his batch sequence; garment color
    frequently mismatches the label word.
  - `xiaobaie`: 81 options (`/81`); its DHGate share link is in the
    tracker sheet.
  - `top_source` (Moose Knuckles, outerwear, 69 options): the size
    view reorders — US-stock options come first (green tag). For this
    store the US block is 13–36, so the grid starts at 13/69. See the
    size-click rule below — 13–36 is this store only.

If the picture-to-option match or numbering is ambiguous, do not guess or file it as verified. Keep the seller's color label exactly as shown, derive the option number from the original carousel sequence, and record the garment's visible color separately. If a confirmed store-specific numbering quirk explains a discrepancy, apply only that documented rule; otherwise flag the item for Robert. Record confirmed new store quirks in the tracker notes and this file.

### Verify the product on DHGate before you search for the photo

Use the DHGate link (from the queue row or the tracker sheet) to open
the store and find the product. Do this for every item — it is how you
know you have the right one:

1. Use the numbering for the product you are working on (e.g. `10/29`)
   and compare it with the numbering shown at the bottom of the picture
   on DHGate (the option thumbnails show the number). Find the one
   where the numbering matches.
2. When the numbering matches, click on the product — the color should
   show. If the color does not show, select a size, and the color
   should come up then.
3. If that color matches the color you are working on, you can be sure
   it is the correct product and the correct picture. That is the
   confirmation — do not skip it.
   **If the color identifier was not given** (queue row blank — Robert
   only gave store + numbering to go fast), this is also how you find
   it: the color that shows after you click a size IS the color
   identifier. Record it in the tracker and the catalog.
4. If the numbering and the color do not line up, stop and flag it to
   Robert — do not guess.

## Finding the color identifier and the warehouse — the size-click rule (2026-11-14)

On a DHGate listing there are TWO views, and they do not show the
options in the same order. Confusing them is the easiest way to file
the wrong color or the wrong warehouse. Learn the principle once and
apply it to every store.

**Canonical numbering comes from the original listing picture sequence.**

- Before clicking a size, swipe the product's option pictures in order. A picture marked 1/N is option 1/N, 2/N is option 2/N, continuing through N/N. Preserve that original number; it does not change.
- After clicking a size, DHGate may prioritize USA-stock options at the beginning of the grid (look for the green USA tag). This is a display reorder only. Match each grid picture to its original carousel image and retain its original N/N. For example, the documented `top_source` listing shows USA options 13–36 first, then non-USA options 1–12, then 37–69. The non-USA sequence resumes at 1; the numbers are not restarted or reassigned by grid position.
- Verify each listing: USA ranges vary by store. The 13–36 example applies only to `top_source`.

**One click gives you two answers: the color identifier and the
warehouse.**

- **DHGate source-color label:** record the exact text DHGate shows for the selected option, including spelling and capitalization. If it appears only after selecting a size/option, read it there. The label can be inaccurate about the garment's actual color (for example, seller says “Brown” while the pictured item is pink). Keep that seller label verbatim for ordering, and record the visible/public garment color separately from the photo. Never replace one with the other.
- **Warehouse:** in the size view, a small green tag on an option
  photo means USA shipping. Check EVERY option — a listing can be
  all USA, all China, or mixed; never assume from one option.
- **Record the warehouse for every product** in the tracker sheet
  (Product Cross-Reference), back end ONLY. The warehouse itself is
  NEVER public-facing. What the public sees is only the shipping
  time: USA warehouse = 7 to 9 days, China warehouse = 15 to 20
  days.
- **If a warehouse cannot be determined** from the page, say so in
  the tracker Notes — do not guess.

**The picture-match safety rule — do this before you take any
information from the size view.**

- The picture in the size grid MUST be the same coat as the picture
  in the numbering view (the picture you started from). Compare
  them first. Only once the pictures match do you take the color
  identifier and the warehouse from that option.
- If the pictures do not match, stop and flag it to Robert — do not
  guess, and do not take the color or warehouse from a picture that
  is not the same coat. Matching pictures is how we stay sure.

**How to navigate the grid (your thought process).**

1. Open the DHGate link. Note the picture-order number of the coat
   you are working on (e.g. 1/69).
2. Click a size. The grid appears.
3. Scan the grid for green tags to spot the US-stock block. It is
   usually first — but not guaranteed (see the flag rule below).
4. Find the exact option image by matching it to the original carousel picture, not by its current grid position. USA-stock pictures may appear first; non-USA options may follow them.
5. Record the original carousel number, exact DHGate source-color text, and warehouse for that matched option. Separately record the garment's visible color.

**Worked example — top_source, Moose Knuckles, outerwear, 69
options.** The picture view runs 1 of 69 to 69 of 69. 1/69 is the
all-black coat. Click a size and the grid starts at 13/69: the US
block is 13 through 36 (24 coats). 1/69 is NOT US stock, so in the
grid it sits right after the US block — the first option after 36.
13/69 IS US stock, so it is first in the grid — it is NOT in grid
position 13. **13 through 36 is this store's US range only.** On
another store, apply the same principle with whatever that store's
US range is; never carry 13–36 to another store.

**Flag rule.** US stock is usually first in the size view, most of
the time — but if you ever see a US-stock option that is NOT first
in the grid, tell Robert so he can update the rule. Some listings
have no US stock at all; then the grid runs in picture order.

## Step 2 — Get the real photo (reverse image search first)

**DHGate / seller listing images are leads only.** Never save a
DHGate or seller image as the catalog photo. Customers must see
photos of the authentic product. Use reverse image search and the
priority retailer / resale sites to locate the real product photo.
This rule was reinforced on 2026-11-08 after DHGate-sourced images
were saved by mistake and removed (the whole `casualyn` folder and
the `museround27` folder were trashed the same day — do not re-add
DHGate photos there or anywhere).

**Check Drive and the tracker first.** Before any reverse image
search, check whether the same item / photo is already in Drive or in
the tracker list. If it is, keep the photo that is already there — no
reverse image search needed. Still record the new source (store +
DHGate source link) for the new item, so Robert has the option of
which source to order from. The photo then has two sources.

Order of search for the real, unedited photo:

1. **Reverse image search first** — the highest priority. If it finds
   a site with the actual image, use that. **Always include the brand
   name in the search** (e.g. Balenciaga) so the results are only that
   brand's pictures — a reverse image search without the brand pulls in
   unrelated lookalikes.
2. Then the priority sites in order — Reversible, Vestiaire Collective,
   Grailed, Editorialist, Saks Fifth Avenue, StockX — then Kering DAM,
   MR PORTER, eBay, Mercari, and other listing/retailer sites.
3. The photo link Robert posted, if he posted one.

The real photo must show the **full, correct brand name** as it
appears on the authentic product. Search for that same exact design
until you find a clear, authentic product photo — front and back.
Product-only images: never whole webpages, listing UI, review text, or
add-to-cart elements. Include the **back view** when the listing shows
one (t-shirts, hoodies); skip it when it doesn't make sense (socks).
If Robert sent the real photo himself, use it as-is after a visual
check.

**Duplicate photo — same image, two sources.** If the search turns
up the SAME real photo already used for another item from a different
store, tell Robert you already have an image for it — but still save
the source for the new one. Do not save a second copy of the photo;
reuse the existing file. The image then has TWO sources: record both
— the first item's store + source link, and the new item's store +
source link — in the tracker notes and catalog notes for both items,
so either order resolves to the right source.

### Photo sources — priority order (set by Robert, 2026-11-09)

When a search surfaces several of these sites, use them in this order.
If one of these sites comes up, prioritize it over other sites.

1. Reversible (reversible.com)
2. Vestiaire Collective (vestiairecollective.com)
3. Grailed (grailed.com)
4. Editorialist (editorialist.com)
5. Saks Fifth Avenue (saksfifthavenue.com)
6. StockX (stockx.com)

Still usable, below the priority list: Kering DAM — Balenciaga official
photo library (balenciaga.dam.kering.com); MR PORTER (mrporter.com) —
photos came through Reversible listings whose details are "provided by
MR PORTER", not directly.

Also seen in search results but not used for a photo yet: Farfetch,
Bergdorf Goodman, Cettire, Lyst. eBay and Mercari were in the original
search order but have not been used for this catalog.

**Verify every photo visually before saving.** Confirm it matches the
design, color, and details of the item Robert selected. Prefer clear,
well-lit product shots over lifestyle or model shots when both exist.
