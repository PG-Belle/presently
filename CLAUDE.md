# Presently

Belle's holiday gift tracker. Tracks gifts for ProductsGo staff, Auragami staff, home (nanny), family and friends, year after year, with budgets, a shopping list and printable gift tags.

Live at https://presently-gifts.web.app (Firebase project `presently-63110`, Hosting site `presently-gifts`; the old site `presentlyhqpresently-gifts` serves moved/index.html, which forwards every path, query and hash). Data in Firestore. Google sign-in.

## Layout

```
public/index.html          the whole app: HTML, CSS and JS in one file (no build step)
public/list.html           shareable kid wishlist page (?k=kid key, ?f=family key), self-contained like index.html
functions/index.js         findDeals: Claude + web search finds where to buy a wishlist item (secret ANTHROPIC_API_KEY); linkInfo: reads a pasted link's page title
public/manifest.webmanifest, icon-*.png, apple-touch-icon.png   add-to-home-screen bits
firebase.json              hosting (serves public/) + Firestore rules
firestore.rules            users/<uid>/items/* owner only; wishlists/* and families/* open by unguessable key, no listing; slugs/<name> maps short kid links like /cole to a kid key
```

Keep it a single self-contained `index.html` with no bundler unless Belle asks otherwise. Firebase is loaded with the compat SDK from gstatic, and the project config comes from the Hosting reserved URL `/__/firebase/init.js`, so there is no config or API key in the repo.

## Run and deploy

```
firebase emulators:start --only hosting,firestore,auth   # local, serves /__/firebase/init.js
firebase deploy                                           # hosting + rules
firebase deploy --only hosting                            # page changes only
firebase deploy --only firestore:rules,functions          # rules and findDeals (GitHub Actions deploys hosting only)
```

Opening `public/index.html` straight from disk works too, but without Firebase it runs signed out on localStorage only.

## Data model

One Firestore doc per person plus one `settings` doc, under `users/<uid>/items/`. Mirrored to localStorage (`presently.v1`) as an on-device copy; signed out, the app runs on that copy, and on first sign-in with an empty account the local list is uploaded.

```js
// person
{ type:'person', id:'p_x', name, group:'pg', also:['friends'] /* optional extra groups */, birthday:'YYYY-MM-DD'|'--MM-DD' /* no year */|'', started:'YYYY-MM-DD'|'' /* work start */, age:null|n, ageYear,
  icon:'', photo:'' /* small jpeg data URL */, links:[{url}], notes, budget:''|n,
  gifts:[{ id, name, price, url, got, year, occasion:'holiday'|'birthday'|'anniversary' }] }
// wishlists/<kidKey>  (kid link; kid can add, star, remove)
{ owner:uid, kid:'Cole', fam:<famKey> /* for Share my list */, amazon? /* kid's Amazon wishlist link */, items:[{ id, name, note? /* details: color, size */, url, star:0|1|2, tier:0-3, added, by?, gotYear? }], updated }
// families/<famKey>   (family link; the kid page can share it, so it hides claimer names)
{ owner:uid, kidKey, kid, claims:{ <itemId>:{by,at} }, research:{ <itemId>:{name,at,summary,options} } /* function only */, quota }
// slugs/<name>  { owner, k }   short kid link presently-gifts.web.app/<name>
// a person with a wishlist has wish:{k,f,s?}  (s = short link name)
// settings
{ budgets:{ '2026':1500 }, groups:[{id,label,color}], from, greet, tagStyle:'burst'|'eye'|'spark' }
```

Default groups: ProductsGo (`pg`), Auragami, Home, Family, Friends. Holiday progress counts only holiday gifts (birthday and anniversary gifts are tracked but not counted) in the selected year; "spent" sums prices of gifts marked got.

## Features (keep working when changing things)

People with photo or icon, birthday or age (age ticks up yearly), wishlist links, notes, per-person budget. Groups with filter chips and a Groups editor; a person has one main group plus optional "Also in" groups (filters, counts and group gifts include them). "Add a team" (paste many names into a group, optional same gift for each). "Gift for all <group>" (one gift added to everyone in the filtered group, with Undo). Gifts with got-it circles and a "Got it!" sticker. Past years per card. Summary boards with year switcher, budget bar, Christmas countdown. Birthdays-coming-up and work-milestone (1, 5, 10, 15+ yr) chips, tenure on cards, tap-to-cycle fun facts. Calendar view: 12 months of birthday lunches and work anniversaries, plus a Missing dates table that saves on change, and Paste dates (paste staff sheet rows, matched by name within a group, preview then Update with Undo; a birthday without a year keeps a year already saved). Shopping list view. Gift tags (canvas preview, 10 per letter page PDF via jsPDF). Search. Sample people. Backup / import (JSON copy and paste, or choose a .json file). Undo toasts. Tiles or list layout on People. Kid wishlists: made from the person editor, kid link to add and star, family link to claim ("I'm getting this"; gifts someone else claimed sit in a closed Already taken section with no names, since kids can reach this link), kid page "Share my list" sends the family link (share sheet, else copy), the Wishlist button on a person card opens the list in-app (claim with "I'm getting this" or "Got it"; both add the gift to the card, linked by gift.wid; name shared with the family page via localStorage presently.me), kid can save an Amazon wishlist link (amazon.*, a.co, amzn.to only) that the family view shows as a button, "We got it" moves an item to Already got, edit an item's name and link; the kid page hides family-added and already-got items, paste a link and the name fills in (linkInfo function reads the page title, else words from the link), "Add from any app" (iPhone Shortcut opens list.html?k=..#add=<link>, computer bookmarklet passes ?add=&t=), and "Find where to buy" (findDeals, about 10 to 30 cents a search, so it is a small link shown only on items without a link; cached 7 days, 15 lookups per list per day).

## Staff gifting

PG staff each get four holiday items: Book, Library card holder + card, Cash bonus (cash goes inside the book with the card), Small gift to open. Work anniversary gifts at 1, 5 and 10 years. Monthly birthday lunches. Staff data lives in Firestore, never in this repo.

## Design

Retro sale-flyer look: black ground, cream hairline frames, flat color, no outlines on shapes.

- Colors: bg `#0d0c0b`, card `#171513`, cream ink `#f6ecd4`, soft `#b8ad96`, blue `#4b87c9`, pink `#f08da4`, yellow `#f5b945`, green `#2f9b4c`, orange `#ee7b2f`, red `#e8483f`, sky `#8fbbe8`
- Type: Rammetto One (uppercase) for display and buttons, Poppins for body
- Signature pieces: arched double-line cream frame with green starburst medallions; header scene of a green sunburst flanked by pink pillars with eyes, red and orange half-domes; pink pill CTA with a hard yellow offset shadow
- Phone first: 44px tap targets, 16px inputs, chips scroll sideways on phone, bottom-sheet modals

## Rules

- No em dashes anywhere in UI copy or docs. Use periods, commas or colons.
- Keep copy short and direct.
- After changes, check the page at phone width (390px) and desktop.
