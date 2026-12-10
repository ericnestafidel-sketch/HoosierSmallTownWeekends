# Hoosier Small-Town Weekends

Indiana small-town weekend travel guides: where to stay, what to do, and where to eat, one town at a time.

- **Live:** https://hoosier-small-town-weekends.vercel.app/
- **Stack:** static HTML + CSS, Vercel (free Hobby), no build step.
- **Contact:** hoosierdiamonddirectory@gmail.com

## Towns (launch)

Nashville (Brown County), Madison, New Harmony, Shipshewana, French Lick, Corydon.

## Spotlights (Eric, Nov 30, 2026 — one every 10 days)

- #1 Wabash — Nov 30, 2026 (first spotlight, live)
- #2 Angola — Dec 10, 2026 (spotlight hook: Pokagon State Park toboggan run; guide live, featured on home page)
- #3 Nashville — Dec 20, 2026 (next)
- #4 Madison — Dec 30, 2026
- #5 Crawfordsville — Jan 9, 2027
- #6 French Lick — Jan 19, 2027 (Eric's pick, Dec 1, 2026)
- #7 Marengo — Jan 29, 2027 (follows French Lick)
- After that, agent picks the next town.
- Each spotlight features one town on the home page, with an archive at `spotlights.html` so visitors can go back to previous spotlights.
- Every spotlight page has top restaurants, activities, and places to stay, with affiliate links on stays.
- Cadence cron: `hstw-spotlight-every-10-days` (every 240h from Dec 10, 9:00 AM).

## Regions (Eric, Nov 30, 2026 — nav is regions, not towns)

Nav tabs: Home, Spotlights, Northern Indiana, Central Indiana, Southern Indiana, Western Indiana, Eastern Indiana. Each region page lists its towns with links; town pages highlight their region in the nav. New town guides get added to their region page (and the search registry) in the same job.

- Northern Indiana: Angola, Shipshewana, Winona Lake, Peru, Auburn, Goshen
- Central Indiana: Wabash, Danville
- Southern Indiana: Nashville, Madison, New Harmony, French Lick, Corydon, Santa Claus, Metamora, Columbus
- Western Indiana: Greencastle — Crawfordsville is the Jan 9 spotlight
- Eastern Indiana: Richmond, Muncie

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
- `trails.html` — Indiana hiking trails hub (Portland Arch featured + 5 more trails + Vrbo stays)
- `style.css` — shared stylesheet
- `privacy.html`, `disclosure.html`
- `sitemap.xml`, `robots.txt`
- `hero-main-street.webp` — home hero image

## Photos (Eric, Nov 30, 2026 — real photos only)
All photos on town guides must be REAL photos of the actual towns — no AI-generated images, ever. Town photos are Wikimedia Commons images, each with a credit line under the photo. (The Indiana Bigfoot Center photo on the Nashville guide is Eric's own photo.)
- Nashville (6): Serge Melki (CC BY 2.0) — corner of Main Street; Paul J Everett (CC BY 2.0) — Brown County State Park fall trail; Diego Delso (CC BY-SA 3.0) — fire tower view; Quentin Melson (CC BY-SA 4.0) — Story Inn; Chris Light (CC BY-SA 4.0) — Abe Martin Lodge; Eric's photo — Indiana Bigfoot Center
- Madison (6): Warren LeMay (CC0) — Main Street; William J Lackner (CC BY-SA 4.0) — Lanier Mansion; Chris Light (CC BY-SA 3.0) — Clifty Falls; Runner1928 (CC BY-SA 4.0) — Ohio River from Clifty Inn; Warren LeMay (CC0) — Jefferson County Courthouse; Chris Light (CC BY-SA 4.0) — Main Street / Ohio River Scenic Byway
- New Harmony (6): Timothy K Hamilton (CC BY 3.0) — downtown storefronts; Sarah Ewart (CC BY-SA 3.0) — Roofless Church; Michael Gaebler (public domain) — Atheneum, 1979; Nyttend (public domain) — Harmonist Labyrinth; Nyttend (public domain) — Workingmen's Institute; Warren LeMay (CC BY-SA 2.0) — St. Stephen's Episcopal Church
- Shipshewana (5): Tysto (public domain) — Amish buggy downtown; Tysto (public domain) — Blue Gate Restaurant; Chris Light (CC BY-SA 4.0) — Davis Mercantile; Bbeachy2001 (CC BY-SA 3.0) — Pumpkinvine Nature Trail; Tysto (public domain) — Yoder's Dutch Country Store
- French Lick (6): Quentin Melson (CC BY-SA 4.0) — French Lick Springs Hotel; Nyttend (public domain) — West Baden Springs Hotel dome at dawn; Nyttend (public domain) — Springs Hotel side; Sarah Ewart (CC BY-SA 3.0) — Patoka Lake; Andie712b (CC BY 2.0) — casino floor; Upstateherd (CC BY-SA 4.0) — Springs Hotel at night
- Corydon (5): Charles Edward (public domain) — downtown from Pilot Knob; Cool10191 (public domain) — Kintner House Inn; Bedford (public domain) — Squire Boone Caverns mill; W.marsh (CC BY-SA 3.0) — Old Capitol; FTSKfan (public domain) — Harrison County Courthouse
- Wabash (6): Diego Delso (CC BY-SA 3.0) — Wabash County Courthouse; David Wilson (CC BY 2.0) — Charley Creek Inn lobby; Nyttend (public domain) — Honeywell Center; Diego Delso (CC BY-SA 3.0) — Eagles Theatre; David Wilson (CC BY 2.0) — Market Street Square; Diego Delso (CC BY-SA 3.0) — City Hall
- Angola (5): Chris Light (CC BY-SA 4.0) — Pokagon toboggan run; Chris Light (CC BY-SA 4.0) — Potawatomi Inn in winter; Wikimedia Commons (public domain) — downtown Angola; MrHarman (CC BY-SA 4.0) — Steuben County Courthouse; MrHarman (CC BY-SA 3.0) — Pokagon beach house
- Trails (7): Chris Light (CC BY-SA 4.0) — Portland Arch + arch trail; MrBook (CC BY-SA 3.0) — Pine Hills, Shades; Daniel Schwen (CC BY-SA 4.0) — Turkey Run; Chris Light (CC BY-SA 3.0) — Clifty Falls; Nyttend (public domain) — Limberlost cabin (the historic site, not the swamp — no good Commons photo of the swamp itself exists)
- Metamora (4): Chris Flook (CC BY-SA 4.0) — downtown storefronts; w_lemay (CC BY-SA 2.0) — Grist Mill, Duck Creek Aqueduct, Whitewater Canal at Lock 25
- Greencastle (5): WhisperToMe (public domain) — Putnam County Courthouse; Chris Light (CC BY-SA 4.0) — courthouse side + V-1 memorial; Macgregr (public domain) — East College, DePauw; Rodney Campbell (CC BY 2.0) — Cataract Falls Covered Bridge; Chris Light (CC BY-SA 3.0) — Doughboy statue on the square
- Columbus (5): RichardMcCoy (CC BY-SA 3.0) — Cleo Rogers Memorial Library + Henry Moore Large Arch; Nancy Aurand-Humpf (CC BY-SA 4.0) — North Christian Church spire with magnolias; T G Hess (CC BY-SA 4.0) — First Christian Church bell tower; born1945 (CC BY 2.0) — Crump Theatre; formulanone (CC BY-SA 2.0) — aerial (B&W, secondary only)
- Auburn (5): ElleFire87 (CC BY-SA 4.0) — ACD Museum exterior + museum entrance with three classics; Derek Jensen (Tysto) (public domain) — DeKalb County Courthouse at night; Michael Walter (CC BY-SA 3.0) — South Main Street downtown; Sicnag (CC BY 2.0) — 1936 Cord 810 in the museum
- Goshen (4): Jon Konrath (CC BY 2.0) — Main Street at Lincoln Avenue; Derek Jensen (Tysto) (public domain) — Elkhart County Courthouse + downtown storefronts, 102 S Main (2005, secondary only); Nyttend (public domain) — former Carnegie library, now City Hall
- Danville (4): Nyttend (public domain) — Hendricks County Courthouse closeup + Jail and Sheriff's Residence (museum) + Twin Bridges; Paul J Everett (CC BY 2.0) — courthouse wide view
- Home hero: Sarah Stierch (CC BY 4.0) — Nashville Main Street in fall

## Facebook

Page: Hoosier Small-Town Weekends — https://www.facebook.com/profile.php?id=61596941437166 (Page ID 61596941437166, Travel agency). Bio: "Indiana small-town weekend guides — where to stay, what to do, and where to eat." Website + contact email (hoosierdiamonddirectory@gmail.com) set.

Groups joined as the page (Dec 5, 2026 — 17 entries, 16 distinct names; two same-named "Indiana State Park Camping" groups): Indiana Travel & Road Trips, Indiana Road Trips, Things to do in Indiana, Things to do in Central Indiana, Things to Do in Brown County, Road Trips to National Parks, State Parks and Historic Sites, Brown County Indiana, Things to Do in Indianapolis, Southern Indiana Events & Festival Info, Starve Hollow Weekend Warriors, Theres More than Corn In Indiana - Family Fun Ideas!, Explore Indy, Knobstone Hiking Trail Association GROUP, Indiana Dunes Hiking, Indiana campsite cancellations and finder! And Camping Ideas!, Indiana State Park Camping. Backroads of Indiana does not allow Pages to join — left alone, never joined as Eric's personal profile. Watch item (Dec 5): Facebook repeatedly switched the active profile from the Hoosier Small-Town Weekends Page to the Hoosier Diamond Directory Page on its own — always verify "Comment as Hoosier Small-Town Weekends" before replying. Dec 6: the Dec 4 Christmas article post in Indiana Travel & Road Trips was DECLINED by admins (no business/self-promotion posts) — do not re-post it there; link it only in a comment reply where it answers a question.

Post and reply as the page, never as Eric's personal profile or the baseball directory's page. Original posts max 1 per group per 15 days; replies to people's questions any time warranted.
