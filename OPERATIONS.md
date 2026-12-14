# Designer Depot — Current Operating Manual

Last reconciled against the connected Original Drive and current repository structure: 2026-12-14.

This document is the current process authority for product sourcing and photo publication. It supersedes dated operational statements in older sections of `WORKFLOW.md` where they conflict. Historical batch counts and item statuses in old docs are context only; always check the live Sheet, Drive, and production site before acting.

## The goal

For every item Robert wants to sell, preserve a reliable chain:

**DHGate listing and selected option → exact store/color/number → verified real-product photos → Drive files and links → complete private product record → published Vercel product → owner-facing order that identifies what to buy.**

An agent should be able to start from a DHGate link, screenshot, or partial details and fill in the verified missing information without making Robert retype facts that are already visible. If the product or option cannot be identified with confidence, record the gap and request a visual selection; never invent an identifier.

## Which system does what

| System | Purpose | Current rule |
|---|---|---|
| This repository, `designer-clothing-catalog` | Agent instructions, source/photo research process, historical reference data | Not the storefront source code. |
| `designer-depot-storefront` GitHub repository | Website code, live catalog behavior, product page/card presentation, cart and owner order relay | Use the current live Vercel source as the base for website edits. |
| Vercel / designerdepotusa.com | Production storefront | Verify a product on the live domain before marking it published. A preview or stale product URL in a Sheet is not proof. |
| Designer Depot photo picker | Review/selection UI for Drive photos | Separate Vercel app. Its choices are not proof that a product is published. See `PHOTO-PICKER.md`. |
| Google Drive and named Sheets | Private operational source of truth | Use the BJ Original account and the live files in My Drive > `designer clothing`; never copy private file IDs or secrets into this public repo. |

## Google Sheets and Drive map

Find each file by exact title in the BJ Original Google account. These files currently exist; this guide records their observed purpose and tabs. Live metadata/headers win if a sheet changes.

### Product sourcing and identity

1. **Designer Catalog - Sourcing Queue** — DHGate work waiting to be researched. Its `Sheet1` has columns for queue number/date, store, numbering, color identifier, DHGate source link, category/brand, photo-reference link, status, result/Drive folder plus photo files, and notes. Read the full row and notes before acting. Update the status and result only after doing the work and verifying it.
2. **Designer Catalog - Product Cross-Reference** — completed DHGate/source records and legacy cross references. Current tabs are `Sheet1`, `Amiri Option Mapping`, and `PandaVault`. The main `Sheet1` includes the source label/store/category, public product name/color, DHGate ordering link, Drive filenames, retail price, source color, website request code, photo-reference link, warehouse/shipping fields, and supplier-cost notes. The `PandaVault` tab is a compact cross-reference; do not use it in place of the full PandaVault data sheet.
3. **PandaVault Catalog - Product Data** — source of truth for PandaVault records. Its `Sheet1` includes SKU/item number, brand/source brand, product type/category, public title/description, sizes and size chart, supplier price, warehouse, Weidian ordering link/option, photos in Drive, Drive folder link, source record ID, PandaVault link, Designer Depot page link, and supplier English title. Use SKU/item number to match. Do not send PandaVault items through the DHGate option-number workflow.
4. **Designer Catalog - Product Cross-Reference → PandaVault tab** — convenience lookup for PandaVault SKU, item number, title, supplier price, PandaVault URL, product URL, and catalog/size-chart row. If this summary disagrees with the full PandaVault data sheet, investigate and use the full source data sheet as the supplier-data authority; update the cross-reference as part of the same verified change.

### Changes, shipping, and source research

5. **Designer Depot - PandaVault supplier changes** — PandaVault supplier gallery/listing change log. Current `Supplier changes` tab records item number, change type, product title, difference description, Drive product folder, supplier page, added/removed photo links, site status, Drive notes, supplier details/size chart, and front-view result. Use this to record verified additions, removals, publication changes, and front-photo checks. Do not add Drive comments.
6. **Designer Depot - Shipping Rates and Quotes** — shipping evidence, not the product source catalog. Tabs: `Published rates`, `Quotes`, `Notes`, and `Vendor products`. Keep method, item type/count or weight, destination, quote date, currency, evidence/source, and whether a number is an exact quote or an estimate distinct. Do not treat one method's price as a universal rate.
7. **Designer Clothing Source List** — directory of supplier and photo-reference sites, their use, supported categories, status, and operational notes. A “photo reference” source is for identifying/photographing the product; it is never the buying link.

### Drive structure

- Canonical working root: **My Drive > designer clothing**.
- DHGate product photos follow the existing category/brand/store/color-or-option hierarchy. The store folder identifies the seller; the source label/option folder identifies the exact listing variant. Preserve that mapping.
- **Pending Pictures** is an excluded intake/review area for source screenshots. It is not a public photo library and must not feed the storefront or public photo picker.
- PandaVault product photos are organized under **category > brand > pandavault > SKU**. The PandaVault data sheet's Drive folder link is the locator for a product's final photo folder.
- **PandaVault - New Products** currently exists as a separate intake/staging folder. Check its current contents and status before treating a product as filed or published.
- There may be category folders and supplier-specific subfolders with similar names. Follow the actual Drive parent path and SKU/item number; do not choose a folder by name alone.
- Keep supplier screenshot/reference images clearly marked and excluded from public galleries. Never publish images showing DHGate UI, supplier option numbers, badges, or altered/obscured branding.

## Product intake: DHGate

Robert may provide a listing URL, screenshots, option numbers, colors, store details, or only some of those. Begin with the queue if the item is already recorded. Search the Cross-Reference and Drive before making a duplicate record.

### Capture the exact source option

1. Record the exact DHGate item URL and seller/store name. If a share link redirects, resolve the final item URL and keep the exact original link too if it is the link Robert uses.
2. Open the listing's **Product** tab to understand the listing and its photos; Product-tab image position is not the variant number. Open **Color** and record the selected variant's displayed index exactly as **Color (n/N)** (for example, Color (1/14)). Inspect every color variant in the listing when Robert asks for a full listing audit. This Color-tab index is the source-option numbering to save for that variant; preserve numerator and total.
3. For each Color (n/N), select a size to reveal the literal seller label, usually shown as “Color: …”. Record it verbatim as the **DHGate source-color label**. The size grid may prioritize USA-stock options (often green US Stock tags); that is a display reorder only. Match the grid image back to the Color-tab variant and retain its Color (n/N), never infer its number from grid position. For the documented top_source listing, USA options 13–36 appear first, then non-USA 1–12, then 37–69; this ordering is store-specific. Check warehouse for the selected option and record unknowns as unverified.
4. Keep the source-color label separate from the garment's actual/public color. Seller labels can be arbitrary or inaccurate (for example, “Embroidery B has no mesh on both sides-1,” or seller “Brown” for a visibly pink garment). Preserve the exact label for sourcing; record the visual/public color separately. Never substitute one for the other. If label, variant match, or warehouse is unclear, mark it unverified rather than guessing.
5. Capture available SKU/item code, sizes, supplier price, and shipping/warehouse clues. Distinguish quotes from estimates and retain evidence for changing facts.
6. If the site blocks access, use the owner's screenshot or the selected option on an authorized live browser. A blocked page is an unknown, not evidence that the link or option is empty.
7. Add or update the appropriate row in **Designer Catalog - Sourcing Queue**. Fill what is verified, keep unknown fields blank/“Needs verification,” and record exact remaining questions in Notes. Do not transfer a guessed source color into the public product color.

### Match the authentic product photo

DHGate listing images may be blurred, cropped, altered, or have letters/logos obscured. They are **search clues only** and must not become the public product photo.

1. Search Drive and the Cross-Reference first for an already verified match. Reuse a matching product record/photo set only when product construction, pattern, brand details, and selected color all agree; record the new DHGate source separately.
2. Use a clean crop of the selected DHGate option as the reverse-image-search input. Do not include app chrome or unrelated products. Do not modify the evidence copy.
3. **Apify first when available:** check whether an appropriate image/reverse-search actor is available and authorized. Read its current input schema and cost/limits, submit the image URL or file as supported, and capture actor name, run date, query/input image, candidate URLs, and result evidence. If the actor supports a text/query field, include the known brand and useful product terms (for example, image + “Balenciaga hoodie”) to narrow candidates; if it does not, run a separate brand/product text search. Review results manually. An actor match is a lead, never automatic proof. Do not hard-code an actor ID or credential in this repository unless the current tool/account has verified it; never store secrets here.
4. **Browser fallback:** if Apify is unavailable, unsuitable, or inconclusive, use image search/visual-search through an available browser (Google Lens/Google Images, Bing Visual Search, or equivalent), then search the product name/brand and distinctive details. Open promising results at the original source; do not rely on search-result thumbnails alone.
5. Compare the candidate with the supplier lead: silhouette, pocket/zip/button layout, seams, print/embroidery placement, labels, hardware, and color. Confirm it is the same exact product and selected color, not merely a similar style. If no confident match exists, mark it blocked/needs review.
6. Prefer a real, unedited product photo with the full branding visible. Record the exact photo-reference page URL separately from the DHGate buying link. Never substitute a retailer price for supplier cost or set retail price from a photo source.
7. Visually inspect the complete selected photo set and designate the front view for garments. For non-sneaker garments, the first published image must show the front whenever a verified front exists. Sneakers are excluded from this front-first rule. Do not claim front/back when the angle is uncertain.
8. Search for duplicates before copying. Keep supplier originals. Never delete photos just because a supplier gallery shrank or changed. Delete only byte-identical/visually identical duplicates after verifying that the retained source copy exists. Do not add Drive comments; leave existing comments untouched.

### Save, link, and reconcile every image

For each product/color/angle:

- File the selected image under its established product/color folder. Keep a stable filename that contains the product identifier and sequence/angle; preserve existing naming patterns where they already work.
- Record the **Drive product-folder link and direct Drive file link for each selected photo** in the relevant private Google Sheet row. A folder link alone does not identify which front, back, or color image is meant.
- Also record the photo-reference URL (where the authentic photo was found) separately from the Drive URL (where Designer Depot's copy is stored) and the DHGate source URL (where the item is bought).
- Track which Drive images are currently used by the live site. For each product, record a publication state and the exact live product URL. Use the corresponding storefront record to identify which image is the current cover; do not guess from filename order.
- If a background edit is requested, save the edited image as a new file in the same product/color/angle folder, link it in the sheet, update the storefront image, and preserve the unedited original.
- Do not mark “in Drive,” “on site,” “front confirmed,” or “complete” until verified at that destination.

**Current data gap found during this reconciliation:** the DHGate Cross-Reference `Sheet1` has a plain “Photo files in Drive” filename field but no dedicated Drive folder URL/direct image URL or live-site status columns. The PandaVault data sheet already has a product folder link; the PandaVault supplier-changes log already has added/removed photo links and site status. Until the DHGate sheet is deliberately extended, put verified Drive URLs in the existing Notes/Agent result fields without replacing or overwriting other notes, and flag the row as needing structured-link cleanup. A future cleanup should add explicit columns for Drive folder, direct photo links (front/other angles), website status, live product URL, current cover image, and last verified date. This avoids making a second competing inventory.

## Publish to the live Vercel storefront

1. Confirm the product record is complete enough to publish: exact source link/store/variant, public title/brand/category/color, sizes and size chart if available, supplier price and retail price kept distinct, photo-reference URL, Drive folder and per-photo links, and front-view status.
2. Check the live production catalog and product page by stable SKU/item number or DHGate source key. A Drive folder, PandaVault page, photo-picker selection, preview URL, old repository snapshot, or image in a sheet does not mean the item is live.
3. Make website changes only in **designer-depot-storefront**. Start from the source commit for the current live Vercel production deployment. Use a new branch and preserve earlier production versions for rollback. Do not copy the old `catalog.json`/CSV into the storefront unless the current storefront code explicitly uses it.
4. Add the public product fields and photos to the actual storefront source. Keep supplier store, DHGate/Weidian buying link, supplier option, supplier SKU/cost, warehouse, and private photo provenance out of customer-facing copy.
5. Ensure an owner-facing order request resolves each selected variant back to its private source record. It should include public product/title, selected color/size/quantity, plus exact source platform, store, buying URL, source option/color/number, supplier SKU/item number, and relevant supplier cost/warehouse when available. Never send the supplier-only metadata as customer-facing product copy.
6. Deploy when the owner requests a change. Verify the deployment reaches Ready, the production domain points to it, and the live listing/detail page shows the intended photo, title, color, sizes, and price. Then update the Sheet's website status/live URL/current cover photo and change log.
7. If the live site and sheet disagree, inspect both and record the discrepancy; don't silently overwrite the known source-of-truth data.

Suggested website-state values for the Sheets: **Not reviewed**, **Not on site**, **Ready to publish**, **Published**, **Needs correction**, **Removed from site**. “Unknown” should remain explicit. Make state changes only after checking the live domain.

## Make Drive-only photos easy to find

The safe future inventory is a view of existing rows, not another free-standing catalog:

- Every product row gets a stable product key (SKU for PandaVault; source key/option for DHGate), Drive folder link, direct image links, live status, product URL, and current cover-photo link.
- A simple filter/view can then show **Drive photos present + website status = Not on site**. A second view can show missing links, unverified front views, and listing discrepancies.
- Reconcile by product key and exact file ID/filename. Compare the Drive images in the folder to image URLs referenced by the live storefront. Do not count a product as published just because the row has a website URL from a preview deployment.
- Until the DHGate tracker has the structured link/status columns, a complete Drive-only/not-on-site report cannot be generated reliably from its filename text alone. Do not claim the backfill is complete; build it from Drive file IDs and live storefront records.

## Order and privacy requirements

When a customer submits an order request, the private owner email/order record must retain a one-to-one mapping for every line item:

- customer-facing product title and exact variant;
- customer-selected color, size, and requested quantity;
- supplier platform and store;
- exact supplier buying link;
- supplier color/option label and numbering, preserving punctuation/leading zeroes;
- supplier SKU/item number, if available;
- supplier cost and warehouse, if available;
- Drive product folder and the selected photo/cover link for fast identification.

Missing source details must be visibly marked “not verified” in the owner record. Never make a customer pay or imply stock is reserved merely because a source record exists. Keep customer's name/address/phone and private ordering details out of GitHub, public product data, and Drive comments.

## Quality checks before calling an item complete

- [ ] The source listing opens or the blocking reason and evidence are recorded.
- [ ] Store, source item/option number, and chosen source color are verified.
- [ ] The real item and color match visually; the source image is not merely similar.
- [ ] Photo-reference URL, Drive folder URL, and direct Drive file URLs are distinct and correct.
- [ ] The front is the first storefront photo for a garment (sneakers exempt), or the unresolved angle is clearly flagged.
- [ ] Original files are preserved; no non-duplicate photo was deleted; no new Drive comments were added.
- [ ] Sheet data links to the exact product/photo and carries verified publication status.
- [ ] Live Vercel product page and owner-facing order details resolve to the exact source option.
- [ ] “Complete” is recorded only after each destination is read back and verified.
