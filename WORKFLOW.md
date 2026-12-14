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
- After clicking a size, DHGate may prioritize USA-stock options at the beginning of the grid (look for the green USA tag). This moves pictures visually but does NOT renumber them. Match each grid picture to the original carousel picture and retain its original N/N. After the USA-priority block, the remaining options keep their original numbers; do not restart counting and do not use grid positions as numbers.
- Verify the current listing rather than assuming the same USA block/range for every store. A documented store-specific range applies only to that store.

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

**DHGate alters branding** — a letter or number changed, the name
blocked or truncated (e.g. "balen" instead of "Balenciaga"). DHGate
images and screenshots are **leads only. Never save a DHGate image as
the catalog photo.** This rule was corrected firmly on 2026-11-08
after 53 DHGate images were saved by mistake and had to be deleted
(the whole `casualyn` folder and the `museround27` folder were trashed
the same day — do not re-add DHGate photos there or anywhere).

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

The real photo must show the **full brand name, unedited** — never a
version with the name blocked out or edited out, and never a version
where a letter has been changed or the brand made to look different
(e.g. "balen" instead of "Balenciaga"). Search for that same exact
design until you find the real, unedited version — front and back.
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

**Verify every photo visually before filing it** — open it and look:
front/back as labeled, full branding, no UI, no gallery badges
(crop a badge off if one is baked into a screenshot he sent, the way
the `6/10` badge was cropped off Pink 13/81's detail shot).

### Verified photo-source methods

- **Grailed:** `https://www.grailed.com/api/listings/<id>` returns the
  full listing JSON, including the `photos` array in carousel order
  with direct `media-assets.grailed.com` URLs (1440×1440). Download
  with `Referer: https://www.grailed.com/`.
- **Editorialist:** the page HTML blocks direct reads, but the
  thumbnail CDN works:
  `https://editorialist.com/thumbnails/600/<path>~<color>_<ts>_<n>.webp`
  (indices from 0 upward in carousel order; 403 means no more photos;
  only the 600px size works). Files arrive gzip-compressed — decompress
  before use. Convert webp to JPEG for Drive.
- **Vestiaire Collective:** image pattern
  `https://images.vestiairecollective.com/images/resized/w=1024,q=75,f=auto,/produit/<slug>-<id>-<n>_2.jpg`
  (n = 1..N in carousel order; files arrive as webp — convert to JPEG).
- **MR PORTER** (Reversible listings whose details are "provided by MR
  PORTER" use this set): variant pattern
  `https://www.mrporter.com/variants/images/<product_id>/<variant>/w2000_q60.jpg`
  — variants `in` (front flat), `ou` (on-model front), `cu` (close-up)
  are the ones that exist.
- **Saks Fifth Avenue:** `https://cdn.saksfifthavenue.com/is/image/saks/<productID>_<COLOR>?wid=1200&hei=1600&qlt=90&resMode=sharp2&op_usm=0.9%2C1.0%2C8%2C0`
  — a 404 returns a small placeholder JPEG; real photos are much larger.
- **StockX:** `https://images.stockx.com/images/<Product-Name-Slug>.jpg?fit=fill&bg=FFFFFF&w=1200&h=800&q=80&dpr=1&trim=color`
  (wrong slugs 404).
- **Kering DAM (Balenciaga official):**
  `https://balenciaga.dam.kering.com/asset/<uuid>/Medium/<style>_F.jpg?v=3`.

### When the photo cannot be found

- **Reversible** blocks direct reads (Cloudflare challenge) and the
  live browser frequently never loads — ask Robert for screenshots of
  the photos, or for him to open the link in the live browser and hand
  control back. Record the link/title in the catalog with status
  "link found - photos pending" and move on; do not invent a photo.
- **DHGate pages** block direct reads (403) and are blocked for plain
  page fetches. The share link's redirect target (the item URL) can
  usually still be resolved from the redirect headers — that gives you
  the item ID. Screenshots from Robert are the reliable unblock path.
- Never claim a photo exists until it is verified in the Drive folder.

## Step 3 — Get the real product name and real color

From the photo's source listing (the photo reference link), take the
**real product name** (the retailer's title) and the **real color**
(what the garment actually is). The real color is what the AI detects
from the garment in the photo — never the store's color name (the store
called 7/100 "Gold"; the garment is black, so the public color is
Black). If no retailer listing can be found,
use a working title (e.g. "Balenciaga BB Logo Crewneck Sweatshirt —
working title, real name TBD") and mark the status accordingly — never
invent a real name.

**Prices: never take a price from a photo-reference link.** The price
on those pages is irrelevant and must not be recorded. Prices go in
ONLY when Robert provides them himself — he will tell you later. The
DHGate ordering cost (e.g. $20.50, $62.12) may be noted in the notes
field; it is an ordering cost, not a retail price.

**Same item, different colors = one website listing.** When two items
are the same real product in different colors (different source
numberings, e.g. 11/100 and 12/100), they are ONE listing on the
website, told apart by public-facing color — not two listings. Record
each item's public color (Robert gives it, e.g. 11 = white, 12 = black)
in the tracker / catalog notes. The website shows small color circles
on the listing itself (see README.md "Listings — one item, several
colors"): the shopper sees the other colors without opening the listing,
and clicking a circle swaps the color shown on the listing card. This
applies to every listing with different colors of the same style — not
only the ones Robert grouped by name. Whenever two items are the same
product in different colors, group them into one listing the same way,
whether Robert said so or the agent identified it.

**The cart must remember the exact variant.** When a shopper adds a
color to the cart, the order must carry that color's backend record —
source label, store, DHGate source link, and numbering — so Robert
knows exactly which one to order. The public color alone is not enough.
Each color variant keeps its own backend record in the tracker and the
catalog; the site builder must pass the selected variant's record
through to the order, never the listing's default variant.

**The swatch circle must match the garment.** For each color variant,
look at the photo and use AI vision to read the garment's overall /
dominant color, then record it as the item's swatch color (a hex value
when possible, otherwise the closest named color) in the tracker notes
and the catalog notes, next to the public color. The circle on the
listing is filled with that swatch color — never a generic color from
the name alone. A hoodie that photographs cream gets a cream circle,
not pure white.

## Step 4 — File it in Drive

Structure: `designer clothing` → `<category>` → `<brand>` →
`<store>` → `<color label>` (one subfolder per color, named by the
label, e.g. `Black 10/29` — Drive accepts `/` in the name).

- **Drive root:** `designer clothing` — find it by name in Drive.
  (Folder IDs are not kept in this repo; open folders by name.)
- Category folders: hoodies, sweatshirts, tracksuits, outerwear, jeans.
  **Sweatshirts go in their own `sweatshirts` folder under the right
  brand; hoodies go in `hoodies`.** A crewneck with no hood is a
  sweatshirt, not a hoodie. Under the category folder the structure is
  the same: brand → store → products (one subfolder per color label).
- **The AI detects the garment type from the photo** — hoodie,
  sweatshirt, or long-sleeve t-shirt — and that decides the category.
  A hood means hoodie; a crewneck with no hood is a sweatshirt; a
  lighter, thinner long-sleeve without a hood is a long-sleeve
  t-shirt. The category in the queue or tracker is only a starting
  guess — if the AI's detection differs, file it under the detected
  category and update the sheet.
- Brand folders: Balenciaga under hoodies and under sweatshirts; Louis
  Vuitton under hoodies; Purple Brand under jeans.
- Store folders (under Balenciaga unless noted): damai2023,
  xiaobaie, hzqsq901208; museround27 under Louis Vuitton (empty —
  photos deleted, see below). `hzqsq901208` also has a folder under
  `sweatshirts > Balenciaga` (Black 10/29, moved 2026-11-09 — it is a
  crewneck sweatshirt). Create a store folder when a new store
  appears.
- Photo files inside a color folder are named
  `<label>-front.jpg`, `<label>-back.jpg` (plus `-detail`,
  `-model.jpg`, etc. when more views exist), where `<label>` is the
  source label lowercased with spaces as hyphens
  (e.g. `black-10-29-front.jpg`).
- **File names (global rule, set 2026-11-09):** the actual file names
  can be different versions of the file name so they do not duplicate
  each other (different suffixes — `-front`, `-back`, `-detail`,
  `-model-front` — are versions of the same file name). But the
  **folder must have the closest match** — the folder name is the exact
  color identifier + numbering label (e.g. `Black 10/29`), never a
  paraphrase.
- **Verify after uploading:** list the folder and confirm the files
  are there with the right names. Never report an item as filed until
  the Drive listing confirms it.
- Standing permission: uploads, renames, moves, and organizing within
  folders proceed without asking. **Confirm before permanent
  deletion** — prefer reversible trash.

## Step 5 — Update the tracker sheet (same time as Drive)

Google Sheet **"Designer Catalog - Product Cross-Reference"**,
inside the `designer clothing` Drive folder. Open it by name — you
are integrated with Sheets.

Columns A–N: Source label | Store | Category | Real product name
(for website) | Real color | **Source link (DHGate — order from
here)** | Photo files in Drive | Retail price (leave blank unless
Robert gave it) | Date added | Notes | Source color name | Color
identifier | Numbering | **Photo reference link (NOT a source —
never order from here)**.

- **Every new item gets a row at the same time its photos go to
  Drive.** Append after the last row.
- **The tracker is ONLY for updating after the reverse image search
  finds the pictures that will actually be used.** Do not put an item
  in the tracker while it is still to do — until its photos are found
  and filed, it lives ONLY in the queue. Write the row only after the
  AI color identification in Step 3 — the Real color column takes the
  AI-identified actual color of the garment, not the source color
  identifier.
- **Fill every gap when you update the tracker.** When you write or
  update a row, check the whole row for missing links and missing
  data. If the source link (column F) or the photo reference link
  (column N) is missing, get it there — from the queue row, the drop,
  or the source where you found the photo. If any other data is
  missing (real name, real color, photo files), get that there too.
  If you cannot find it, say so in Notes and flag it to Robert — do
  not leave a blank silently.
- **Rows 8–21 are 14 legacy placeholder rows** ("Not recorded (legacy
  site ID lv-7090…)") that predate this work. Do not delete them
  without Robert's say-so — new appends land after them.
- **Always read the sheet back to verify** the row landed correctly.
  A successful write proves the API accepted the request, not that the
  sheet reads correctly.
- If a **new store** appears, also add a row to the **"Designer
  Clothing Source List"** sheet (in the `designer clothing` folder,
  open it by name):
  Source name | Link | Use (Photo reference / Ordering / Both) |
  Type | Brands — best for | Clothing types — best for | Status
  (Confirmed / Potential) | Notes | Date added.

## Step 6 — Update this repo and commit

Update all three files, then commit them together:

- **`catalog.json`** — one object per item. Fields: `source_label`,
  `source_color_name`, `color_identifier`, `numbering`, `store`,
  `category`, `brand`, `public_name`, `public_color`, `drive_folder`
  (path by folder names), `photo_files` (array), `retail_price_usd`
  (null unless Robert gave it), `date_added`, `status`, `notes`,
  `source_type`. The two links (`source_link`, the DHGate ordering
  link, and `photo_reference_link`, where the real photo was found)
  live ONLY in the tracker sheet — never in this repo. The `meta` and `naming_rules` sections at the end
  are the standing rules — keep them current if a rule changes.
- **`catalog.csv`** — same items, flat, same column order as the
  header row. Keep it in sync with `catalog.json`.
- **`README.md`** — add a row to the "Current items" table and, if
  anything is still pending on the item (name TBD, photos pending),
  a bullet under "Pending / blocked items".
- Commit with a clear message naming the item, e.g.
  "Add Black 10/29 hzqsq901208 BB logo crewneck sweatshirt (real
  photo supplied by Robert)".
- **Verify by reading the file back from the repo** after the commit.

## The rules, in one place (do not break these)

1. **Authentic photos only.** DHGate/seller images are leads, never
   the saved image. Reverse image search first, then the priority
   sites in order (Reversible, Vestiaire Collective, Grailed,
   Editorialist, Saks Fifth Avenue, StockX), then other retailer /
   listing sites. The real image does not have to come from the
   brand's own website — but the full brand name must be visible and
   unedited.
2. **Two names, never mixed.** Source label (folder/file names) is
   for ordering; real product name is what customers see. The
   public-facing name must match the photo.
3. **Two links, never mixed.** Source link = DHGate ordering link
   ONLY. Photo reference link = where the real photo was found ONLY.
   The photo reference link is never part of an order. Both links
   live in the tracker sheet — never in this repo.
4. **Per-item record.** Every product carries store name, source
   link, color identifier, numbering, and photo reference link as
   separate fields in the tracker sheet — nothing parsed out of a
   label at order time. This repo carries the store, color
   identifier, and numbering; the two links stay in the tracker.
5. **Prices only from Robert.** Never from a photo-reference link.
6. **File it everywhere at once.** Drive photos + tracker row +
   catalog.json/csv + README, in the same pass. Verify each one by
   reading it back.
7. **If a store is TBD, the order cannot be placed.** Say so plainly.
8. **When Robert corrects you, record the reason** — in the tracker
   notes, the catalog notes, and this file — so the correction never
   has to be made twice. (Example: the hzqsq901208 2-place lag.)
9. **Photo count (global rule, 2026-11-09).** 3 photos per product at
   least; extra angles only if they are not redundant or repetitive;
   2 if 3 is not possible, 1 if 2 is not possible. Robert's per-item
   instruction overrides.
10. **File names may vary; the folder must match (global rule,
    2026-11-09).** File names can be different versions of the file
    name so they do not duplicate; the folder name must be the closest
    match — the exact color identifier + numbering label.
11. **Same item, different colors = one listing (2026-11-09).**
    Group them; tell them apart by public-facing color. The listing
    shows color circles on the card itself — clicking a circle swaps
    the shown color without opening the listing.
12. **Swatch circles match the garment (2026-11-09).** Read the
    garment's overall / dominant color from the photo with AI vision;
    the circle is filled with that color, as closely as possible —
    never a generic color from the name alone. Record the swatch color
    (hex when possible) in the tracker and catalog notes, next to the
    public color.
13. **The cart carries the variant's backend record (2026-11-09).**
    When a color is added to the cart, the order carries that
    variant's source label, store, source link, and numbering — so
    Robert knows exactly which one to order. Never substitute the
    listing's default variant. The order must also translate the
    public-facing color back into the source color: a customer orders
    public Black, the order gives Robert source Gold 7/100 (the
    garment is black; the store calls it Gold). And the order shows
    Robert both ends: what the customer saw and ordered (public name,
    public color, photo) AND what is source-facing (source label,
    store, source link, numbering) — so he knows what they see and
    what to order.
14. **The AI detects the garment type (2026-11-09).** The AI looks at
    the photo and detects whether the garment is a hoodie, a
    sweatshirt, or a long-sleeve t-shirt — and that decides the
    category on the website, so it is categorized correctly. A hood
    means hoodie; a crewneck with no hood is a sweatshirt; a lighter,
    thinner long-sleeve without a hood is a long-sleeve t-shirt. The
    category in the queue or tracker is only a starting guess — if the
    AI's detection differs, file it under the detected category and
    update the sheet.
15. **Duplicate photo, two sources (2026-11-09).** If the same real
    photo is already used for another store's item, tell Robert you
    already have an image for it — but still save the new source.
    Reuse the existing photo file (no second copy); record BOTH
    sources in the tracker and catalog notes for both items, so the
    image carries two sources and either order resolves to the right
    one. Check Drive and the tracker first, before any reverse image
    search: if the photo is already there, keep it and skip the
    search — but still record the new source, so Robert has the
    option of which source to order from.
16. **Public color comes from AI, not the source label (2026-11-10).**
    Use AI to identify the actual color of the garment from the photo
    — that is the public-facing color in the tracker and on the
    website. The source color identifier stays in its own column;
    never use it as the public color. Robert's word for the public
    color wins over the AI reading; a disagreement gets flagged.
17. **No blank left silently (2026-11-10).** When you update the
    tracker, fill every missing link and every missing piece of data
    you can find; flag what you cannot find in Notes.
18. **Every queue row carries all the context Robert gives for that
    item (2026-11-10).** The queue row is the agent's complete brief:
    store, brand, category, color identifier, numbering, DHGate source
    link, photo reference link — and in Notes, everything Robert says
    about the item: which other queue items it shares one listing
    with, any public-facing color he states, how many photos to use,
    where the pictures go, anything else. If Robert states a public
    color, record it; if he does not, the agent identifies it with AI
    (Step 3) — never leave it to be guessed. Read the whole row,
    including Notes, before starting; never work from the numbering
    alone.
19. **Size-click rule: picture order is the numbering; the grid is
    reordered (2026-11-14).** On DHGate, the picture/swipe order is
    the numbering and never changes; the size-view grid puts US-stock
    options first and is NOT the numbering. One size click gives both
    the color identifier and the warehouse (green tag = USA). Record
    the warehouse (USA/China) in the tracker, back end only; the
    public side shows only the shipping time (USA 7-9 days, China
    15-20 days). Before taking any information from the size view,
    check the picture in the grid matches the picture in the
    numbering view. If US stock is ever not first in a grid, tell
    Robert.

## PandaVault — a second supplier source (2026-11-21)

PandaVault is a supplier catalog site Robert added on 2026-11-21.
Its store name in Drive and the sheets is **pandavault**. It works
differently from DHGate — do not run pandavault products through
the DHGate workflow above.

- **Its data lives in its own sheet:** Google Sheet "PandaVault
  Catalog - Product Data" in the `designer clothing` Drive folder.
  That sheet is the source of truth for pandavault products. Do
  NOT put pandavault products in the cross-reference tracker or
  the sourcing queue.
- **The source data IS the public data.** Title, description,
  clothing type, and colors are used on the website exactly as
  the source lists them. There is no source-vs-public color
  split, no numbering, no color remapping, and no reverse image
  search — the source photos are the product photos.
- **One product = one listing.** Each product is keyed by the
  supplier's own SKU (the source uses the same code as its item
  number). Keep the SKU on the back end only; it is how a
  customer order is matched to the supplier item to buy.
- **Ordering:** each row of the PandaVault sheet carries that
  product's supplier ordering link (a Weidian item link). When a
  customer orders a pandavault product, find its row by SKU in
  the PandaVault sheet and order from that link. A few products
  have no ordering link; they are flagged in the sheet and
  cannot be ordered until a link exists.
- **Photos:** filed in Drive under `designer clothing >
  <category> > <brand> > pandavault > <SKU>`. The sheet's Drive
  folder link column points at each product's folder. Use the
  product's photos in source order; the first photo is the
  display photo.
- **Sizes** come from the source — the sheet carries each
  product's sizes and an English size chart.
- **Prices:** the sheet's CNY figures are the supplier's supply
  prices — back end only, never publish them. The public retail
  price is set by Robert, same as every other product.
- **Warehouse / shipping:** the sheet records the source
  warehouse per product; the public shipping time follows the
  warehouse rule already in this workflow (China warehouse =
  15 to 20 days; the warehouse itself is never shown publicly).
- **Status (2026-11-21, updated 2026-12-04):** the full pandavault
  catalog (1,874 products / 21,499 photos) is extracted into the
  PandaVault sheet and filed in Drive (completed 2026-11-21).
  Ongoing supplier changes since then are tracked in the Google
  Sheet "Designer Depot - PandaVault supplier changes" and handled
  under the maintenance rules below.
### PandaVault storefront & Drive maintenance rules (2026-12-04)

These rules govern all ongoing maintenance of pandavault products
on the storefront and in Drive. Supplier changes are tracked row
by row in the Google Sheet "Designer Depot - PandaVault supplier
changes" (new listings, photo gallery changes, listing changes).

1. **Adding new supplier photos — same product only.** When
   PandaVault adds new photos to an existing product, add those
   photos to the storefront product only if they belong to the
   exact same product, style, and design. Verify by the product
   ID / assigned identifier (SKU) before copying. Never add a
   photo of a different product to a product.
2. **Do not remove existing storefront photos.** If a PandaVault
   listing drops in photo count (for example 12 photos down to
   9), keep the existing photos on the storefront as long as it
   is the same product. Never delete a photo just because the
   supplier removed it.
3. **No Google Drive image commenting.** Do not add comments to
   individual images or folders in Google Drive to log additions
   or removals. (This replaces the earlier practice of commenting
   copied photos as current.)
4. **Single-pass front-view audit, with tracking.** Whenever you
   work on a product — adding photos or aligning supplier data —
   run the front-view audit in the same pass: check whether the
   product's display photo shows the front view. Record the
   result in the dedicated "Front view" tracking column of the
   supplier changes sheet: **Confirmed** (has front view) or
   **Needs front view**. Never re-audit a product already marked
   Confirmed.
5. **Fix back-view display photos.** If a product's display
   photo shows the back of the garment and a front view exists
   in the same product's photo set, make the front view the
   display photo (first position) for that product, and record
   the change in the supplier changes sheet. If no front view
   exists in the set, mark the product **Needs front view**
   instead.

**Handoff status (2026-12-04).** Completed this pass, per the
rules above:

- **Photo sync:** 93 products processed. 61 new supplier
  listings had their full photo sets copied to Drive (883
  photos); 32 gallery-change products were verified against
  Drive (23 photos copied — the rest were already present
  despite stale sheet statuses). Per-product results are in
  the supplier changes sheet (Site status + Drive notes).
- **Front-view audit:** run in the same pass. All 93 products
  are **Confirmed** in the sheet's "Front view" column. The
  14 products previously flagged "Front view unavailable or
  unclear" are marked **Needs front view**. The front-view
  audit for the remaining catalog was NOT run — pending the
  owner's direction.
- **Display fixes:** 2 products had back-view display photos
  with a front view in the set; the front view now holds the
  display position in Drive. Recorded in the sheet's Drive
  notes.
- **Duplicate sets:** 6 Drive folders contain byte-identical
  duplicate photo sets under `__fh-` file names alongside
  the `-current-` set (flagged in the sheet's Drive notes).
  Not removed — awaiting the owner's decision. Do not
  re-upload these products' photos.
- **File naming** for copied photos: new listings use
  `<SKU>-current-<NNN>`; gallery additions continue the
  existing sequence, with added photos as `-current-`.
- **Do not redo:** before working any product, check the
  sheet's Front view column and Drive notes. Products marked
  Confirmed with photos copied are done.

### Connector quota fallback — Original Drive first (2026-11-21)

Use the native ChatGPT Google Drive connector for the **Original** account
`bj.parnell1@gmail.com` first. Original Drive is the source of truth.

If that connector returns an upload-quota block:

1. Do **not** re-upload a full product or brand set. Inventory the product
   folders in Original Drive and build a list of only the exact missing
   PandaVault photo filenames. The SKU in both the folder name and every
   filename is the duplicate-prevention key.
2. Stage only those missing files in the native ChatGPT Google Drive connector
   for `bj.parnell10@gmail.com`, under a clearly temporary root folder named
   `PandaVault — <brand> — Remaining Upload`. Mirror the final structure
   beneath it: `<category>/<brand>/pandavault/<SKU>/<filename>`.
3. Before using the fallback again, wait at least three hours and test
   `bj.parnell1@gmail.com` with one file from the verified-missing list. If
   the upload succeeds, continue filing directly into Original Drive. If it
   remains blocked, continue the missing-only staging set in `bj.parnell10`.
4. When Robert merges a staging set into Original Drive, verify the SKU folders
   and filenames there first. Only then move the temporary `bj.parnell10`
   root to Drive Trash (recoverable); never permanently delete it by default.

Do not put staging-drive folder IDs or links in this repository. Keep the
PandaVault sheet's Drive-folder links pointed at the final Original Drive
product folders, not temporary staging folders.

## Agent handoff — PandaVault Louis Vuitton import

Read this section first when taking over the PandaVault job. It is the exact
restart point, including what to retrieve, where to file it, and how to avoid
duplicates.

### Scope and priority

- Import every published product whose source brand is exactly **Louis Vuitton**.
  The source snapshot currently contains **77 products and 790 original photos**:
  outerwear 32/292, knitwear 5/50, hoodies 1/8, shirts 2/17, long-sleeves 4/36,
  t-shirts 7/74, trousers 13/112, and scarves 13/201.
- Finish winter outerwear first (coats, padded jackets, and down jackets), then
  continue through the remaining categories.
- Preserve PandaVault source data exactly for public-facing use. Do not apply
  DHGate renaming, color, or numbering rules to these products.

### What to download and extract

1. Retrieve the single source snapshot:
   `https://pandavault.store/seed-workspace.v2.json`. Do **not** scrape product
   pages one by one.
2. Filter published records where the brand is exactly `Louis Vuitton`.
3. For each record, retain the source brand, name/title, SKU (also the item
   number), description, sizes, English size chart, price, warehouse, Weidian
   link, record ID, and the complete ordered image list. The first source image
   is the display image.
4. Download **only photo URLs whose destination filenames are not already
   present in the corresponding final Original Drive SKU folder**. Keep the
   original image bytes; name every photo with its SKU and sequence, for example
   `pandavault_BB901_001.jpg`.

### Final locations and duplicate prevention

- Final Drive layout:
  `designer clothing/<category>/Louis Vuitton/pandavault/<SKU>/<files>`.
  Each product gets its own SKU-named folder. The SKU in the folder name and in
  every photo filename is the duplicate-prevention key.
- The PandaVault Google Sheet is the product-data source of truth. Keep its
  `Drive folder link` directed to the final **Original Drive** SKU folder only.
  Never write staging Drive links or IDs into the Sheet or this repository.
- Before uploading or moving a file, inventory the files already in the target
  SKU folder and compare exact filenames. Do not re-upload matching photos.
  Leave unmatched files in legacy flat folders alone until they are audited;
  they are not proof that a source photo is correctly filed.

### Resume procedure

1. Fetch the snapshot, rebuild or read the LV manifest, and audit final
   Original Drive SKU folders against the ordered source-image filenames.
2. Make a verified missing-only queue, ordered: winter outerwear first, then
   the remaining categories.
3. Test `bj.parnell1@gmail.com` (Original Drive) with **one** file from that
   queue before a batch. If it uploads, continue directly to the final SKU
   folders and update the Sheet counts/links only after verification.
4. If that test is quota-blocked, follow the **Connector quota fallback** below:
   stage only verified missing files under `bj.parnell10@gmail.com`, preserving
   the final folder structure. Do not create a second full catalog.
5. On each handoff, update this section's progress snapshot and report:
   source total, correctly filed final-photo count, remaining count, the next
   SKU/category, and whether the Original connector is currently blocked.

### Verified progress snapshot — 2026-11-21

- Source scope: 77 LV products; 790 source photos.
- Correctly structured in Original Drive: **238 photos** (237 re-filed from the
  original flat outerwear folder plus one verified BB901 test upload).
- Still required: **552 source photos**. That includes **54 outerwear photos**
  plus 498 photos in the other LV categories.
- All 77 final Original Drive SKU folders exist. The product rows are already
  present in the PandaVault Google Sheet; do not add duplicate rows.
- The native ChatGPT Drive upload layer rate-limited both linked accounts, so
  changing Drive accounts did not bypass the rate limit. Re-test Original Drive
  after the three-hour wait described below before using any staging fallback.

## Current state (2026-11-08)

- 11 items in `catalog.json` (8 real/done or in-progress, 2 deleted
  sets, 1 paused YUPOO drop, 1 blocked sneakers item).
- Latest filed item: Black 10/29, hzqsq901208 (tracker row 24) —
  **moved to the new `sweatshirts` category 2026-11-09** (crewneck,
  no hood).
- **Sweatshirts is a new Drive category (2026-11-09).** The website
  nav does not have a Sweatshirts category yet — flag to Robert / the
  site builder when it matters.
- **Links per item: confirmed 2026-11-09** — as long as every item has
  its links in the tracker sheet (columns F and N), the repo stays
  link-free. No change.
- **Photo-source priority: set 2026-11-09** — Reversible >
  Vestiaire Collective > Grailed > Editorialist > Saks Fifth Avenue >
  StockX. If one of these sites comes up, prioritize it over other
  sites (see Step 2).
- Source list: 14 entries.
- Work queue: "Designer Catalog - Sourcing Queue" sheet, created
  2026-11-08 — Robert adds rows by voice; the agent works the oldest
  "Queued" row first (see "Work queue" above).
- **Pending:** Black 11/100 (damai2023) — Reversible link found
  (link in the tracker sheet), first 2 photos still needed; Sneakers
  (DHGate Track trainers listing — item number in the tracker sheet)
  — page unreadable, store name + colors unknown, needs screenshots
  or live-browser takeover; Purple Brand YUPOO drop — PAUSED by Robert,
  399 picks selected, do not resume without a new direction; Olive
  40/100 and Pink 13/81 and Black 10/29 real names still TBD
  (working titles in use); DHGate ordering links still missing for
  the four damai2023 items (Green 12/100, Olive 40/100, LightPink
  41/100, Black 11/100).
- **New store (2026-11-14):** top_source — Moose Knuckles outerwear,
  69 options. Screenshots and the DHGate link still to come from
  Robert; the size-click rule above was written for this store. The
  store files under `outerwear > Moose Knuckles > top_source` when
  the work starts.
- **Deleted, do not restore without asking:** all 53 `casualyn`
  files and all 6 `museround27` files were trashed 2026-11-08
  (DHGate-sourced). The 15 authentic casualyn replacements are in
  the trash and restorable if Robert asks; the replacement log is in
  the local working files (`authentic/REPLACEMENTS.md`).

## If your Drive / Sheets access ever breaks

You are integrated with Google Sheets and Drive — open sheets and
folders by name. If that access ever breaks, say so plainly, do
everything above that you can (source the real photos, work out the
store / label / numbering / color identifier / real name), and prepare
the photo files plus the exact tracker row and catalog entries. Then
hand Robert the ready-to-append row and the files — do not claim
anything is in Drive or the tracker until it is verified there.
