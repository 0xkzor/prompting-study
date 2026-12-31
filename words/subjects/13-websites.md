# Websites

Build your page, step by step. 36 words.

## Step by step

### Landing page

Instead of: make a website for my shop
Meaning: One page with one job, like getting a call or an order.
Use it when: You want one page with one job.
What you get: Visitors know what to do. You also know what to leave out.
Say: Plan a landing page for my spice shop. Its one job is WhatsApp orders. List the sections in order.
Steps:
1. Write who the page is for, in one line.
2. Choose one action, like "Order on WhatsApp".
3. List 4 or 5 sections. Remove any that don’t lead to that action.

### index.html

Instead of: make the page
Meaning: The first file a browser opens in a website.
Use it when: You have the plan and want the real page.
What you get: A real page you can open on your own computer.
Say: Create index.html for this plan, with the styles in the same file. No frameworks.
Steps:
1. Make a folder called `my-site`.
2. Save the file inside it with the name `index.html`
3. Double-click it. Your page opens in the browser.

### Local server

Instead of: see it on my laptop first
Meaning: A tiny website host that runs on your own computer.
Use it when: You want to see it before anyone else.
What you get: The page behaves like it will online, before anyone sees it.
Say: Tell me how to run a local server for this folder in PowerShell.
Steps:
1. Open PowerShell inside the folder.
2. Run this: `python -m http.server 8000`
3. Open `http://localhost:8000` in Chrome.
4. Press Ctrl and C to stop it.

### Semantic HTML

Instead of: write it properly
Meaning: Using the right tag for each part: header, nav, main, button.
Use it when: Before Google and screen readers visit the page.
What you get: Google and screen readers understand your page.
Say: Make the page for my spice shop. Use semantic HTML. One h1, real buttons, and a label for every field.
Steps:
1. Ask Claude to list every tag it used and why.
2. Check there is only one `<h1>`.
3. Check that everything you can press is a `<button>` or a link.

### Responsive

Instead of: it looks bad on the phone
Meaning: A page that changes its layout to fit any screen.
Use it when: People will open it on every kind of screen.
What you get: One page works on phones, tablets and laptops.
Say: Make the page for my spice shop. Make it responsive, phone first. Check it at 360, 768 and 1280 pixels wide.
Steps:
1. Press F12 in Chrome.
2. Click the small phone icon.
3. Choose a phone, then scroll the whole page.
4. Tell Claude what looks wrong, with a screenshot.

### Image compression

Instead of: the page is slow
Meaning: Making picture files smaller without a visible change.
Use it when: The page opens slowly because of photos.
What you get: The page opens fast on mobile data.
Say: Use image compression: WebP, under 200 KB each, and load lower pictures later.
Steps:
1. Open `squoosh.app` in your browser.
2. Drop in a photo and choose WebP.
3. Lower the quality until you see a change, then go back a little.
4. Put the new file in your site folder.

### Meta tags

Instead of: show it properly on Google
Meaning: Hidden lines that tell Google the name and summary of the page.
Use it when: You want people to find it on Google.
What you get: A clear title and text in the search results.
Say: Write the meta tags: a title under 60 letters and a description under 155.
Steps:
1. Paste the lines inside `<head>`.
2. Read the title out loud. Would you click it?
3. Use a different title on every page.

### Open Graph

Instead of: the link looks empty on WhatsApp
Meaning: Tags that choose the picture and title shown when a link is shared.
Use it when: You will share the link in chats.
What you get: Your link looks good on WhatsApp and Instagram.
Say: Add Open Graph tags with a 1200 by 630 picture and a short title.
Steps:
1. Make a picture of 1200 by 630 pixels.
2. Upload it with your site.
3. Put its full web address in `og:image`.
4. Send the link to yourself on WhatsApp to check.

### Accessibility

Instead of: can everyone use it?
Meaning: Making it work for people who can’t see, hear or move easily.
Use it when: You want nobody to be left out.
What you get: More people can use it, and it’s easier for everyone.
Say: Do an accessibility check: text contrast, labels, keyboard use and picture descriptions.
Steps:
1. Put the mouse away.
2. Use only the Tab and Enter keys.
3. Every button must be reachable, and you must see where you are.

### Lighthouse

Instead of: is my website good?
Meaning: A free test inside Chrome that gives your page a score.
Use it when: You want a real score, not an opinion.
What you get: Real numbers for speed, access and search.
Say: Here is my Lighthouse report. Fix the 3 problems that will help the most.
Steps:
1. Open your page in Chrome.
2. Press F12 and choose Lighthouse.
3. Choose Mobile, then run it.
4. Give the results to Claude.

## Look and words

### Hero section

Instead of: the first part of the page
Meaning: The top part everyone sees.
Use it when: People leave in 5 seconds.
What you get: People know where they are.
Say: Make a page for my spice shop. Make a hero section: what I sell, one photo, one button.

### Navigation bar

Instead of: the menu on top
Meaning: The links at the top.
Use it when: The menu is long.
What you get: People find things.
Say: Make a page for my spice shop. Keep the navigation bar to 4 links and one button.

### Footer

Instead of: the bottom part
Meaning: The last part of the page.
Use it when: People look for your contact.
What you get: Address and rules are easy to find.
Say: Make a page for my spice shop. Put phone, address, map and opening hours in the footer.

### Testimonial

Instead of: what customers said
Meaning: Real words from a real customer.
Use it when: You have happy customers.
What you get: New people trust you.
Say: Make a page for my spice shop. Add 3 testimonials. I’ll paste the real ones; don’t write any yourself.

### FAQ

Instead of: people ask the same thing
Meaning: Questions and short answers.
Use it when: You answer the same thing daily.
What you get: Fewer calls.
Say: Make a page for my spice shop. Write an FAQ from these 6 real customer questions.

### Sticky button

Instead of: keep the order button there
Meaning: A button that stays on screen.
Use it when: The page is long.
What you get: Ordering is always one tap away.
Say: Add a sticky button at the bottom on phones: "Order on WhatsApp".

### Card layout

Instead of: show the products in boxes
Meaning: Each item in its own block.
Use it when: You show many products.
What you get: Easy to compare.
Say: Make a page for my spice shop. Use a card layout: photo, name, weight, price.

### Favicon

Instead of: the small icon in the tab
Meaning: The tiny picture in a browser tab.
Use it when: Your tab has an empty icon.
What you get: People find your tab.
Say: Make a favicon from the first letter, clear at 16 px.

### 404 page

Instead of: the link doesn’t work
Meaning: What people see on a wrong link.
Use it when: Old links are still around.
What you get: They don’t leave.
Say: Make a 404 page with one kind line and a link home.

### Dropdown menu

Instead of: open more links
Meaning: A list that opens under a link.
Use it when: You have many pages.
What you get: A short menu with room for more.
Say: Make a page for my spice shop. Put the 8 spice types in a dropdown menu that also works by touch.

### Breadcrumbs

Instead of: where am I?
Meaning: Small links that show your place.
Use it when: The site has many levels.
What you get: Easy to go back.
Say: Add breadcrumbs: Home, Spices, Pepper.

### Contact form

Instead of: let them write to me
Meaning: A small form that sends you a message.
Use it when: Not everyone wants to call.
What you get: People reach you at night.
Say: Make a page for my spice shop. Add a contact form with 3 fields, and tell me where the message goes.

### Flexbox

Instead of: put them in one line
Meaning: A way to line things up in a row.
Use it when: Things won’t sit side by side.
What you get: Neat rows that fit any screen.
Say: Make a page for my spice shop. Use flexbox for the row, and let it wrap on small phones.

## Found and fast

### SEO

Instead of: come first on Google
Meaning: Making a page easy for Google to understand.
Use it when: You have a page but no visitors.
What you get: People find you for free.
Say: Do basic SEO for "buy pepper online Kerala". No tricks.

### Keyword

Instead of: what do people search?
Meaning: The words people type in Google.
Use it when: You write new pages.
What you get: You write in their words.
Say: List 15 keywords real buyers may type, and mark the easy ones.

### Sitemap

Instead of: help Google find all my pages
Meaning: A list of all your pages.
Use it when: You have more than a few pages.
What you get: New pages get found sooner.
Say: Make a sitemap and tell me where to send it.

### Structured data

Instead of: show the price on Google
Meaning: Hidden labels that explain the page.
Use it when: You sell products.
What you get: Google may show price and stars.
Say: Add structured data for each product: name, price, stock.

### Alt text

Instead of: what is in this photo?
Meaning: Words that describe a picture.
Use it when: Your page has pictures.
What you get: Blind people and Google understand it.
Say: Write alt text for every photo, under 12 words.

### Lazy loading

Instead of: load the photos later
Meaning: Pictures load only when you reach them.
Use it when: There are many photos.
What you get: The page opens fast.
Say: Use lazy loading for photos below the first screen.

### Minify

Instead of: make the files smaller
Meaning: Removes spaces the computer doesn’t need.
Use it when: You are about to go live.
What you get: Smaller, faster files.
Say: Minify the CSS and JavaScript for the live version only.

### Core Web Vitals

Instead of: Google says my site is bad
Meaning: Google’s 3 scores for speed and comfort.
Use it when: Your site feels slow or jumpy.
What you get: A better feel, and a better chance on Google.
Say: Check the Core Web Vitals and fix the worst one first.

### Layout shift

Instead of: things jump while loading
Meaning: Content moving as the page loads.
Use it when: A button moves just as you tap.
What you get: No wrong taps.
Say: Fix the layout shift: give every image a width and height.

### Analytics

Instead of: how many people came?
Meaning: Counting visits and clicks.
Use it when: You don’t know if anyone comes.
What you get: You see what works.
Say: Add privacy-friendly analytics and count only visits and WhatsApp taps.

### Canonical

Instead of: the same page has two links
Meaning: Tells Google which link is the main one.
Use it when: One page opens from many links.
What you get: Your pages don’t fight each other.
Say: Add a canonical link so /pepper and /pepper?ref=ad count as one.

### Conversion rate

Instead of: they look but don’t buy
Meaning: How many visitors do what you want.
Use it when: You have visitors but few orders.
What you get: You know if a change helped.
Say: My conversion rate is 1%. Give me 3 changes to test, best first.

### Cookie banner

Instead of: do I need that box?
Meaning: Asks before following visitors.
Use it when: You use ads or tracking.
What you get: You respect people and the law.
Say: Do I need a cookie banner? List every cookie my page sets.
