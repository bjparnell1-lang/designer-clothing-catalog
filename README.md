# Designer Depot — Product Operations

This repository is the **product sourcing, image research, catalog, and handoff guide**. It is not the storefront code repository.

## Start here

1. Read [OPERATIONS.md](OPERATIONS.md) for the current end-to-end workflow and the Google Drive/Sheets map.
2. Read [WORKFLOW.md](WORKFLOW.md) only for older supplier-specific details and history. Its dated handoff counts and examples are not current status; verify live records before acting.
3. Treat [PHOTO-PICKER.md](PHOTO-PICKER.md) as an older implementation/handoff note. Verify its URLs, access behavior, and sync status against the current Vercel project before relying on it.
4. Treat `catalog.json` and `catalog.csv` as historical/reference exports unless the current storefront repository proves a live import. Do not assume they publish products.

## Current platform and repositories

- Storefront: [designerdepotusa.com](https://designerdepotusa.com), deployed on Vercel.
- Storefront code: [designer-depot-storefront](https://github.com/bjparnell1-lang/designer-depot-storefront). This is where customer-facing product data and website changes are implemented and deployed.
- Operations handoff: this repository, [designer-clothing-catalog](https://github.com/bjparnell1-lang/designer-clothing-catalog). This is where agents learn the sourcing, photo matching, Drive, Sheets, and publication process.
- Photo review: a separate Vercel picker exists, but its old handoff document was not revalidated during this update. Do not assume picker selections, Drive sync, or picker URLs reflect the current production storefront. Verify the current implementation before use.

## Google Workspace

The canonical Drive root is **My Drive > designer clothing** in the **BJ Original** Google account. Find Sheets by exact title there. Keep customer-facing assets and sourcing records organized by product; do not put private Drive IDs, secrets, or customer data in this public repository.

The named Sheets and their jobs are documented in [OPERATIONS.md](OPERATIONS.md). Their live contents take precedence over dated snapshots in this repository. Never treat a photo-reference URL as the place to buy an item.

## Owner rules agents must preserve

- DHGate images are research clues only; do not publish them as product photography. Match the exact design and selected color to a real, unedited product photo using reverse-image search and visual verification.
- Keep supplier/store names, option labels, item numbers, ordering links, supplier costs, and warehouse details in private operations data and the order-to-owner record. Never expose supplier-only details in the public storefront.
- Preserve exact identifiers, including leading zeroes, hyphens, and option numbering. Mark unknown facts as unverified; never guess.
- Every photo saved or changed must be linked from its product record in Google Sheets. Track whether its product is actually published in the live Vercel storefront.
- For garments other than sneakers, make the verified front view the initial storefront photo. Do not infer the front from carousel position alone.
- Keep supplier originals. When a gallery loses photos, do not delete photos unless they are verified duplicates. Do not add Google Drive comments; leave existing comments as they are.
- When a product-background edit is requested, update the corresponding Drive image as well as the storefront image. Preserve originals and verify the edited file is filed under the right product/color.
- A customer order must resolve back to the exact supplier listing and variant. The owner-facing order detail should include the source store, exact buying URL, source color/option/number, supplier item/SKU when available, and the customer-selected product/color/size/quantity. Keep this mapping out of the customer-facing product description.

## Privacy and change control

Do not commit Google Drive IDs, private sheet URLs, customer details, API keys, or supplier credentials here. For storefront work, use a new branch from the current live Vercel deployment's source, preserve prior versions, deploy changes as requested, and verify the live domain after deployment. Do not overwrite another agent's branch or use a historical preview as the production base.

When an item cannot be matched, filed, or verified, record what is missing in the relevant queue or change log and stop short of claiming completion.
