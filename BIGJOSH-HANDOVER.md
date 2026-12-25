# BigJoshLuxury website: brief for Kiro

## Task
Rebuild this clothing-store mockup as a real, responsive website, then make the edits I ask for. Keep the look and behaviour below unless I say otherwise. Suggested stack: React, Vite, Tailwind.

**The files in `reference-pages/` will not run on their own.** They are Claude Design canvas files (`<sc-for>`, `<sc-if>`, `class Component extends DCLogic`, `/_blob/...` image links). Read them for layout, copy and logic only.

## Business
- A clothing store (not its own clothing label): BigJoshLuxury®
- Line: "Beyond the need to impress."
- Sells shirts, tees, jeans, trousers, shorts, hoodies, slides, caps (confirm hoodies, tees and caps with the owner)
- WhatsApp: +234 916 060 5175 (`https://wa.me/2349160605175`)
- Instagram, Snapchat, TikTok, X: @bigjoshluxury

## Design
- Black and white only; grey `#ececec` behind products, `#f4f4f5` in chat boxes, green `#0f6b35` for WhatsApp send buttons
- Fonts: Bodoni Moda 600 (headings), Figtree 400/600 (body)
- Square corners, 2px black borders on controls, simple and uncrowded
- `assets/bigj.png`: header logo. `assets/logoclean.png`: gradient BigJoshLuxury logo on Home. `assets/logo.png`: plain black version
- `assets/wmsoft.png`: faint hanger watermark, repeated behind page content. Never behind logos or text blocks that need to stay clear (order chat and FAQ have solid backgrounds)

## Every page
- Header: Big J on the left, menu on the right (Home, Shop all, How to order, Contact), current page underlined; wraps on phones
- Footer: black, socials and WhatsApp, links to Home, Shop all, Back to top
- Shop all, How to order, Contact and category pages have a back button

## Pages
1. **Home:** compact hero (gradient logo with a shine sweep, "Shop now", a slideshow of six items changing every 2.2s), "Shop everything" grid of 8 categories, "New in" (4 shirts), order chat
2. **Shop all:** 4 shirts, then 3 items for each other category; tapping goes to the category page
3. **Category pages (8):** grid, then tap an item for its detail view with "Back", sizes and item chat
4. **How to order:** order chat plus three questions (delivery, payment, size exchange)
5. **Contact:** WhatsApp, socials, store address

## Sizes (guesses, confirm with owner)
- Slides 40–45; jeans and trousers 30–38 (even numbers); caps one size; everything else S–XXL

## Order logic
No backend. Nothing is saved. Each chat builds a `wa.me/...?text=` link (URL-encoded, one field per line); the customer presses send in WhatsApp.
- **General chat (Home, How to order):** Item, Colour (White, Black, Grey, Any colour), Size (depends on item), Quantity (1–5), Name, Delivery area. Has Back and Start again.
- **Item chat (category pages):** appears once a size is picked. Asks Name, Address, Email (format checked). Message includes item and size. Has "Change last answer".

## Animation
Sections rise on scroll where supported; product images zoom and tilt on hover; buttons lift. Turn motion off for `prefers-reduced-motion`.

## Still needed
- Real product photos (the clothes are placeholder drawings, not included here)
- Prices (shown as `₦[price]`), store address, answers to the three questions
- Keep product data (name, category, price, sizes, photo) in one file so it is easy to edit
- No cart, online payment or admin panel yet
