# Baby Bat Website Specification

## 1. Project Goal

Create a polished working website for Baby Bat: a dark, gothic-leaning handmade brand currently focused on belts, with selected clothing pieces and caps.

The first version should not try to become a full automated ecommerce platform. It should work as a complete MVP store: visitors can explore products, add items to cart, fill in order details, and send an order request through Telegram.

## 2. Current Brand Reality

Baby Bat currently produces:

- Handmade belts
- One jacket model
- Caps

The brand should not be described broadly as a full clothing brand yet. Belts are the core product and should lead the website.

Current visible product examples:

- Belt Double
- Belt Bridge
- Belt Vintage
- Belt Armor
- Cap Pentagram
- Jacket

Some products may be limited or archived. The interface should support an archive/limited status later.

## 3. Brand Mood

The visual direction should be:

- Dark
- Gothic
- Handmade
- Underground
- Streetwear-adjacent
- Tactile
- Personal
- Slightly raw, but still clean and premium

The site should not feel like a generic luxury store, mass-market fashion template, or bright Shopify theme.

## 4. Visual Language

Important visual cues:

- Black leather
- Silver metal hardware
- Ornate buckles
- Rivets
- Red stitching
- Metal rings and frames
- White-background product photos placed inside dark editorial layouts
- Red handwritten Baby Bat logo as a key accent

Suggested palette:

- Near black / charcoal for the main background
- Deep blue-black for panels
- Desaturated silver for borders and product metadata
- Blood red / hot red for accents, logo moments, active states, and small highlights
- Off-white for readable text

Typography direction:

- Strong readable sans-serif for interface and product information
- Optional italic/editorial style for short quotes, product captions, or atmospheric copy
- Avoid overly decorative gothic fonts for body text

## 5. Website Structure For MVP

Required pages/sections:

- Homepage
- Catalog
- Product detail page
- Cart
- Telegram order form
- About / process page
- Contacts

Homepage should include:

- First-screen brand statement
- Featured belt/product
- Short brand mood/story
- Product categories
- Selected products
- Process/materials block
- Call to action to catalog or order

Catalog should include:

- Product grid
- Filters by category: Belts, Caps, Jacket, Archive
- Product status: Available, Made to order, Limited, Archived
- Price if known
- Short product details

Product detail page should include:

- Gallery
- Product name
- Description
- Materials/details
- Width/size/custom sizing
- Available options
- Status
- Add to cart button

## 6. MVP Order Flow

For the first version, orders go through Telegram.

User flow:

1. Visitor opens a product.
2. Visitor selects available options.
3. Visitor adds the product to cart.
4. Visitor opens cart.
5. Visitor fills in order form.
6. Website sends order request to Telegram.
7. Maker confirms details manually.

Order form fields:

- Name
- Telegram username
- Phone number, optional
- City/country
- Comment
- Cart contents
- Size/custom measurements if needed

Telegram message should include:

- Order date/time
- Customer name
- Telegram username
- Phone, if provided
- Product list
- Selected options
- Quantity
- Comment
- Total estimate, if prices are configured

## 7. Technical Direction

Recommended stack:

- Next.js
- TypeScript
- Tailwind CSS
- Local product data at first
- Zustand or React state for cart
- Telegram Bot API for order messages
- Environment variables for Telegram bot token and chat ID
- GitHub for version control
- Vercel or similar hosting for deployment

No online payment is required in the first version.

## 8. Design Before Full Technical Build

The project should start with design and UX, but the design must be planned around a real store flow.

Recommended design order:

1. Moodboard and references
2. Homepage direction
3. Product card system
4. Product detail page
5. Cart drawer/page
6. Telegram order form
7. Mobile version
8. Implementation

## 9. Google Stitch Prompt

Use this prompt as a starting point:

```text
Create a responsive ecommerce website design for Baby Bat, an independent handmade brand focused on gothic handmade belts, with a small selection of caps and one jacket model.

The brand mood is dark, gothic, underground, tactile, handmade, and streetwear-adjacent. Belts are the main product category. Visual details include black leather, silver ornate buckles, rivets, metal rings, red stitching, segmented belt constructions, and a red handwritten Baby Bat logo on black.

Design these screens:
1. Homepage
2. Product catalog
3. Product detail page
4. Cart drawer or cart page
5. Telegram-based order form
6. About/process page

The site should feel like a dark digital workshop and editorial product store, not a generic luxury template. Use a near-black background, deep blue-black panels, off-white text, silver details, and sharp red accents. Product photos may appear on white backgrounds, but the layout around them should feel intentional and premium.

The order flow does not use online payment yet. It collects customer name, Telegram username, phone, product options, size/custom measurements, and comment, then sends an order request through Telegram.
```

## 10. First Milestone Acceptance Criteria

The first coded prototype is successful when:

- Homepage communicates Baby Bat clearly.
- Catalog displays belts, cap, and jacket examples.
- Product cards and product pages feel consistent with the dark gothic handmade direction.
- Cart can add/remove products.
- Order form collects customer data.
- Telegram order integration is ready or mocked.
- Mobile layout is usable and visually strong.
