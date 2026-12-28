# Client feedback version 2: what changed

Branch `client-feedback-v2`, made from `main` after PRs 4, 5 and 6.
Source deck: *Goodricke Website Feedback 2 v02.pptx* (11 slides). Styles are in one block at the end of
`src/style.css` ("CLIENT FEEDBACK V02, ROUND 2"), plus the hero rules in the round 1 block; then `npm run build:css`.

| Slide | Feedback | Change |
|---|---|---|
| 2, 3 | Logo and hero text should use the screen width; no colour on top of the hero photos (home and inside pages) | Header and hero text now run full width with side margins (`--gk-edge`, 24 to 64px). The overlay, shade and brightness filters are gone. The home and shop hero photos had a dark green grade baked into the files, so they were re-exported with neutral levels (`hero-slide-2/3/4`, `bg1`, `bg2`, desktop and `-m`). Text stays readable with a soft text shadow only. |
| 4, 5, 6 | Gaps still uneven | Section padding was already one value. The space between a heading block and its content varied from 20 to 66px; it is now 40px desktop / 28px mobile on every section (`--gk-head-gap`). |
| 7 | Keep the big hero product cards on the shop page | The three large cards are back. They use the same square, contained photo frame as every other card, only bigger. Placement uses spans and dense packing, so the grid holds when India-only teas are hidden. |
| 8 | Bigger product photo; Subscribe & save missing | Photo fills 84% of its frame (was about 55%) and the gallery column is wider on laptops. Subscribe & save is shown. |
| 9 | FAQ button should just say "Contact Us" | Done. |
| 10 | New order next to the photo | Name, sub description, rating (links to reviews), price, About the tea / Taste / Ingredients tabs (Taste: cup notes, caffeine meter, sweetness meter; Ingredients: nutrition table), Format buttons ("Tea Bags 25 pcs", "Loose 100 g") that also swap the photo, Subscribe & save, Buy more save more, quantity + Add to bag, pincode check. FAQ/Reviews shortcut links removed. Frequently bought together (now follows tea bags vs loose) and Explore the range sit after the pincode check. The story circles and the trust icons row were removed from this column. |
| 11 | Order below the product | Preparation, Certifications, They go together (pairings), The good way effect (image + text), Reviews, FAQs, You may also like. |
| 12 | Footer: highlight the subscribe section | Newsletter sign-up is now a highlighted band directly above the footer on all pages; the footer keeps contact details, links, social and legal. |

## Placeholders to confirm with Goodricke
- Hero photos: colour-corrected from the graded files we had. Original (ungraded) photos would look better.
- Formats per tea, their prices and pack photos (gift set "Loose 100 g" uses a stand-in photo). On Shopify these are variants with variant images.
- Taste notes, sweetness levels, ingredients and the nutrition table (typical values for brewed black tea).
- Buy more save more tiers (2 = 5%, 3 = 10%, 5+ = 15%) and Subscribe & save 10%.
- "They go together" products, and the image and copy for "The good way effect".
- Shop page: most product names do not match the pack in the photo (for example "Earl Grey Classic" shows Khaass). The final product list, with a photo set per tea, is needed.
- Shop page: English Breakfast, Chamomile Blossom and Rose Black Tea have one photo only, and the red Chai pack has no second photo of its own, so its hover photos show the green pack.

## Shop page review (both decks and the brand book)
Styles: "SHOP PAGE REVIEW" at the end of `src/style.css`.
- Banner 320px (300px on phones, was 400px). Arrows moved to the bottom right, clear of the title; stronger text shadow, still no colour on the photo.
- Products and newsletter box use the same side margin as the logo and the title. Five cards per row from 1600px.
- One gap between cards (16px, 8px on phones) and one photo format: the pack sits below the tag and above the dots.
- The three big cards stay (round 2, slide 7) but show three different teas with sharp photos, and names and prices taken from the home page.
- `pack-*.webp` are trimmed copies of existing photos; the cut-off neighbouring packs are gone.
- Phones: the wishlist heart sits below the pack, and the view button is hidden (the whole card already links to the product).
- A filtered or sorted list shows every card at normal size, so results keep their order and leave no holes.
- Load More: 12 to 18 products show first (whichever number ends on a full row), then the rest. The view button opens the product page.
- Card background on all pages is now #F4F6E8 (5% Goodricke Green on Morning Mist) instead of a grey outside the brand palette.
