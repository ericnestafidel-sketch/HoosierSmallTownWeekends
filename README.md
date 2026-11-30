# Hoosier Small-Town Weekends

Indiana small-town weekend travel guides: where to stay, what to do, and where to eat, one town at a time.

- **Live:** https://hoosier-small-town-weekends.vercel.app/
- **Stack:** static HTML + CSS, Vercel (free Hobby), no build step.
- **Contact:** hoosierdiamonddirectory@gmail.com

## Towns (launch)

Nashville (Brown County), Madison, New Harmony, Shipshewana, French Lick, Corydon.

## Spotlights (Eric, Nov 30, 2026 — one every 10 days)

- #1 Wabash — Nov 30, 2026 (first spotlight, live)
- #2 Angola — Dec 10, 2026 (spotlight hook: Pokagon State Park toboggan run; guide in progress)
- #3 Nashville — Dec 20, 2026
- #4 Madison — Dec 30, 2026
- #5 Crawfordsville — Jan 9, 2027
- After that, agent picks the next town.
- Each spotlight features one town on the home page, with an archive at `spotlights.html` so visitors can go back to previous spotlights.
- Every spotlight page has top restaurants, activities, and places to stay, with affiliate links on stays.
- Cadence cron: `hstw-spotlight-every-10-days` (every 240h from Dec 10, 9:00 AM).

## Regions (Eric, Nov 30, 2026 — nav is regions, not towns)

Nav tabs: Home, Spotlights, Northern Indiana, Central Indiana, Southern Indiana, Western Indiana, Eastern Indiana. Each region page lists its towns with links; town pages highlight their region in the nav. New town guides get added to their region page (and the search registry) in the same job.

- Northern Indiana: Angola, Shipshewana (more coming: Winona Lake, Peru)
- Central Indiana: Wabash
- Southern Indiana: Nashville, Madison, New Harmony, French Lick, Corydon (more coming: Metamora, Santa Claus)
- Western Indiana: none yet — Crawfordsville is the Jan 9 spotlight (more coming: Greencastle)
- Eastern Indiana: none yet (more coming: Richmond, Muncie)

## Seasonal theme (Eric, Nov 30, 2026)

- Fall feel now: warm rust/gold `.season` banner on the home page (peak color, harvest weekends, pumpkin patches). Added Nov 30, 2026.
- Winter refresh Dec 15, 2026 (cron `hstw-winter-theme-dec15`): swap the banner to winter copy + cool tones, optionally a snowy hero image. Light theme overall — only the seasonal banner changes.

## Rules

- Hands-off directory, same model as Hoosier Diamond Directory. Free accounts only, never spend money.
- Anonymous — nothing that identifies the owner. Towns are covered like any other town, including Crawfordsville (spotlight #4); never state any personal connection to a town.
- Light theme only.
- Every listing verified against its own source before it goes public. Prices are typical ranges, not guarantees.
- Same affiliate logins as the baseball directory (Booking.com + Priceline via CJ, Amazon tag `hoosierdiamon-20`). Expedia was declined Nov 29, 2026 — do not reapply for ~1–2 months. Vrbo on hold (Expedia Group). Viator + GetYourGuide direct applications still to do.
- Facebook: same profile/page as the baseball directory for now. Monitor relevant Indiana travel/small-town groups — answer first, link only where it helps, no spam. Group rule (Eric, Nov 30, 2026): original posts max 1 per group per 15 days; replies to people's questions any time warranted, no cadence limit.

## Indexing routine (Eric, Nov 30, 2026 — priority from day one)

- The day the site goes live: set up Google Search Console, submit the sitemap, and request indexing — homepage first, then the top town pages, paced.
- Lesson from the baseball directory: Google discovered all 46 pages from the sitemap but indexed only 1 at first, and the daily indexing-request quota ran out after about one page. Pace requests, start with the most important pages, expect indexing to take weeks.
- Keep the sitemap updated as new pages go live. Re-check indexing weekly (cron, set after launch).
- Getting indexed early is the priority — search traffic is what converts.

## Files

- `index.html` — home, hero, search, town tiles
- `<town>.html` — one weekend guide per town
- `style.css` — shared stylesheet
- `privacy.html`, `disclosure.html`
- `sitemap.xml`, `robots.txt`
- `hero-main-street.webp` — home hero image

## Photos (Eric, Nov 30, 2026 — real photos only)
All photos on town guides must be REAL photos of the actual towns — no AI-generated images, ever. Town photos are Wikimedia Commons images, each with a credit line under the photo.
- Nashville: Serge Melki (CC BY 2.0) — corner of Main Street
- Madison: Warren LeMay (CC0) — Main Street
- New Harmony: Timothy K Hamilton (CC BY 3.0) — downtown storefronts
- Shipshewana: Tysto (public domain) — Amish buggy downtown
- French Lick: Quentin Melson (CC BY-SA 4.0) — French Lick Springs Hotel
- Corydon: Charles Edward (public domain) — downtown from Pilot Knob
- Wabash: Diego Delso (CC BY-SA 3.0) — Wabash County Courthouse
- Angola: Chris Light (CC BY-SA 4.0) — Pokagon toboggan run
- Home hero: Sarah Stierch (CC BY 4.0) — Nashville Main Street in fall

## Facebook

Page: Hoosier Small-Town Weekends — https://www.facebook.com/profile.php?id=61596941437166 (Page ID 61596941437166, Travel agency). Bio: "Indiana small-town weekend guides — where to stay, what to do, and where to eat." Website + contact email (hoosierdiamonddirectory@gmail.com) set.

Groups joined as the page (Nov 30): Indiana Travel & Road Trips, Indiana Road Trips, Things to do in Indiana, Things to do in Central Indiana, Things to Do in Brown County. Pending admin approval: Road Trips to National Parks, State Parks and Historic Sites. Backroads of Indiana does not allow Pages to join — left alone, never joined as Eric's personal profile.

Post and reply as the page, never as Eric's personal profile or the baseball directory's page. Original posts max 1 per group per 15 days; replies to people's questions any time warranted.
