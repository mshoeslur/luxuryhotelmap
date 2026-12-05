# Luxury Hotel Map — Project Context for Claude Code

## Project Overview
A single-file interactive luxury hotel map (`index.html`) built with Leaflet.js + CARTO basemap tiles. It plots 2,477 luxury hotels worldwide, color-coded by brand group. `index.html` holds the styles and logic; **the hotel data lives in the owner's Google Sheet** and is loaded at page start.

---

## File Structure
- **`index.html`** — the entire app (was originally named `four-seasons-map.html`)
- **`CLAUDE.md`** — this file

---

## Tech Stack
- **Leaflet.js** (map rendering, pins, popups)
- **CARTO** basemap tiles — Positron (`light_all`) by default, Dark Matter (`dark_all`) in dark mode
  - **CARTO now requires an API key** (since Aug 2026). Without it, every tile is stamped "API KEY REQUIRED".
  - The key lives in one constant, `CARTO_KEY`, next to the map setup code, and is appended to both tile URLs as `?key=`.
  - Free tier: 5M tile requests/month non-commercial, 1M commercial. Key dashboard: https://carto.com/basemaps/apikey/
  - Keep the attribution `© OpenStreetMap contributors © CARTO` (required by CARTO's terms).
- **Vanilla JS** — no build step, no npm, no frameworks
- Single HTML file with embedded CSS and JS

---

## Data Source (IMPORTANT)
- **The Google Sheet is the single source of truth.** Its "Locations" tab is published to the web as CSV; `index.html` fetches it (`SHEET_CSV_URL` near the top of the script) and builds the `FS` array in the browser. Edit hotels in the Google Sheet, never in `index.html`.
- Sheet changes appear on the live site within ~5 minutes (Google's publish cache). Code changes still need a commit + push via GitHub Desktop.
- `rowsToHotels()` maps sheet columns → hotel fields. Required columns (names must not change): Brand, Chain, Location / property, City / region, Region, Latitude, Longitude. Also read: Amenities ("Beach; Spa"), Rooms / keys, Year opened, Year renovated, Official property page, and the collection columns Michelin / Forbes / The Edit / FHR / PHR / LHW / SLH / R&C ("Y" = member). `COLL_COLS` lists them as [sheet header, filter value] in sidebar order; R&C accepts the header "R&C" or the old "Relais & Châteaux".
- Rows without Latitude/Longitude are skipped (that is how the 14 "Not on map" rows stay off the map).
- The Brands filter is built from the data (`buildBrandFilters()`), so a new brand typed into the sheet appears automatically. `Chain` decides pin colour; anything that isn't Accor/Hyatt/Hilton/IHG/Marriott should be "Boutique".
- Opening index.html by double-click may or may not load the sheet depending on the browser; the live GitHub Pages site always does.

## Data Format
In the browser, hotels become a JS array called `FS` (legacy name):

```javascript
const FS = [
  {
    name: "Hotel Name",
    city: "City, Country",
    region: "North America",        // one of the 8 regions below
    lat: 40.7614,
    lng: -73.9743,
    tags: ["Beach", "Spa", "Golf", "Ski"],  // subset of valid tags
    brand: "Ritz-Carlton",          // the actual brand (short name) — see Brand Values below
    chain: "Marriott",              // Accor | Hyatt | Hilton | IHG | Marriott | Boutique — drives pin colour
    collections: ["FHR","LHW"],     // any of "Michelin","Forbes","Edit","FHR","PHR","LHW","SLH","R&C" — always present, [] if none
    rooms: 238,                     // integer or null
    opened: 1904,                   // year integer or null
    renovated: null,                // year integer or null
    stars: null,                    // not currently used
    url: "https://..."              // direct hotel URL, or null if not yet known
  },
  ...
];
```

### Valid Regions
These must match the region buttons (`data-r` values on `.rchip`) exactly, or the button finds nothing.
```
"North America"     USA (incl. Hawaii & Key West), Canada, Bermuda
"Central America"   Mexico, Central America incl. Costa Rica & Panama, all Caribbean islands (incl. Puerto Rico & USVI)
"South America"     Colombia, Peru, Brazil, Argentina, Chile, Ecuador, Uruguay, etc.
"Europe"            Europe incl. Turkey, Cyprus, Russia, plus Morocco, Algeria & Tunisia (owner's choice)
"Middle East"       Gulf states, Saudi Arabia, Jordan, Lebanon, Israel, Oman, Kuwait, Bahrain, Qatar, plus Egypt, Georgia, Armenia & Azerbaijan
"Africa"            Rest of Africa (excl. Egypt & North Africa above), incl. Indian Ocean islands (Mauritius, Seychelles, Zanzibar)
"Asia"              East, South & mainland/Malaysian Southeast Asia, Singapore, Maldives, Sri Lanka, Central Asia (Kazakhstan, Uzbekistan)
"Oceania"           Australia, New Zealand, Fiji, French Polynesia, Palau, plus Indonesia & the Philippines
```

### Valid Tags
```
"Beach"
"Spa"
"Golf"
"Ski"
```

### Valid Chain Values
`"Accor"`, `"Hyatt"`, `"Hilton"`, `"IHG"`, `"Marriott"`, `"Boutique"`

### Valid Brand Values (56) — must match a checkbox in the Brands filter exactly
- Accor: Raffles, Fairmont, Sofitel (incl. Sofitel Legend & SO/), Banyan Tree, Emblems Collection
- Hyatt: Park Hyatt, Grand Hyatt, Andaz, Alila, Thompson, Standard, Unbound Collection
- Hilton: Waldorf Astoria, Conrad, LXR, Signia, Canopy, Curio
- IHG: InterContinental, Regent, Six Senses, Kimpton, Vignette Collection
- Marriott: Ritz-Carlton (incl. Reserves), St. Regis, EDITION, JW Marriott, Luxury Collection
- Boutique: 1 Hotels, Aman, Airelles, Auberge, Belmond, Bulgari, Capella, Cheval Blanc, Corinthia, Dorchester, Firmdale, Four Seasons, Kempinski, Langham, Loews, Mandarin Oriental, Maybourne, Montage/Pendry, Nayara, Nobu, Oberoi, Oetker, Omni, Peninsula, Red Carnation, Rocco Forte, Rosewood, Singita
Naming rules (owner's choice): short names, no "The" (Ritz-Carlton, Luxury Collection, Standard), no "by Hilton" (Signia, Canopy), no "Hotels" (Kempinski, Omni). The sheet's `Brand` column uses the same names.
To add a brand: set `brand` + `chain` on its hotels and add one checkbox to the Brands section (`id="b-NN"`, `value`=brand, `data-chain`=chain, `onchange="brandChanged(this)"`), keeping A–Z order.

## Pin Colors (by chain — `BRAND_COLOR[h.chain]`)
```javascript
const BRAND_COLOR = {
  'Hyatt':        { pin: '#4B77A9', border: '#3a5f8a' },  // metro blue
  'Hilton':       { pin: '#39FF14', border: '#28cc0f' },  // neon green
  'Marriott':     { pin: '#B41F3A', border: '#8f1830' },  // deep red
  'IHG':          { pin: '#E15F27', border: '#b54a1e' },  // orange
  'Accor':        { pin: '#FFCB05', border: '#cc9f00' },  // yellow/gold
  'Boutique' and all 28 Boutique brands:
                  { pin: '#FF1493', border: '#C40F72' },  // bright pink (all Boutique brands)
};
```

---

## Brands Currently Mapped (2,477 hotels total)

### Four Seasons (143 pins — pink, Boutique group)
- Four Seasons Hotels & Resorts — full global portfolio

### Hyatt (284 pins — metro blue)
All use `brand: "Hyatt"`. Sub-brands identified by name:
- **The Standard** (12) — name starts with "The Standard"
- **Thompson Hotels** (20) — name starts with "Thompson"
- **Alila** (19) — name starts with "Alila"
- **Andaz** (34) — name starts with "Andaz"
- **Park Hyatt** (52) — name starts with "Park Hyatt" or "Palacio Duhau Park Hyatt" or "Hyatt Hotel Canberra"
- **Unbound Collection** (67) — name ends with "- Unbound"
- **Grand Hyatt** (75) — name starts with "Grand Hyatt"

### Hilton (319 pins — neon green)
All use `brand: "Hilton"`. Sub-brands by name:
- **Signia by Hilton** (8) — name starts with "Signia by Hilton"
- **LXR Hotels & Resorts** (20) — name contains "LXR Hotels & Resorts"
- **Waldorf Astoria** (44) — name starts with "Waldorf Astoria" or contains "A Waldorf Astoria"
- **Conrad** (55) — name starts with "Conrad"
- **Canopy by Hilton** (52) — name starts with "Canopy by Hilton"
- **Curio Collection** (144) — name ends with "- Curio"

### Marriott (467 pins — deep red)
All use `brand: "Marriott"`. Sub-brands by name:
- **EDITION + St. Regis** (86 combined) — EDITION names end with "EDITION"; St. Regis names start with "The St. Regis" or "St. Regis"
- **The Ritz-Carlton** (124) — name contains "Ritz-Carlton", plus "Hotel Arts Barcelona" and "Sharq Village & Spa, a Ritz-Carlton Hotel". Includes 9 Ritz-Carlton Reserves (Dorado Beach, Higashiyama Niseko, Mandapa, Nekajui, Nujuma, Phulay Bay, Rissai Valley, Siari, Zadún) and Emirates Wolgan Valley, a Ritz-Carlton Lodge (coming soon). Yacht Collection ships are deliberately excluded (no fixed location).
- **JW Marriott** (113) — name starts with "JW Marriott"
- **The Luxury Collection** (144) — name contains "Luxury Collection", plus "Domes White Coast Milos" and "Houston Grand Hotel - River Oaks" (Marriott lists both without the suffix). ITC hotels in India/Sri Lanka are included here.

### IHG (386 pins — orange)
All use `brand: "IHG"`. Sub-brands by name:
- **InterContinental** (229) — name starts with "InterContinental"
- **Regent** (16) — name starts with "Regent" or "Carlton Cannes"
- **Vignette Collection** (27) — name ends with "Vignette Collection"
- **Six Senses** (27) — name starts with "Six Senses"
- **Kimpton** (88) — name starts with "Kimpton" or "Onyria Quinta"

### Accor (274 pins — yellow/gold)
Note: Accor grew from 167 to 274 in a session not recorded here (Sofitel properties, among others), so the sub-brand counts below are out of date.
All use `brand: "Accor"`. Sub-brands by name:
- **Raffles** (24) — name starts with "Raffles" or "Le Royal Monceau"
- **Banyan Tree** (40) — name starts with "Banyan Tree" or "Mandai Rainforest" or "Mamula Island" or "Ubuyu"
- **Emblems Collection** (8) — name ends with "Emblems Collection"
- **Fairmont** (94) — name starts with "Fairmont" or "The Savoy" or "The Plaza Hotel" or "Makkah Clock Royal Tower" or "Rome Cavalieri" or "Grand Wailea" or "The Roosevelt New Orleans" or "Boca Raton Beach Club"

---

### Kempinski (66 pins — pink, Boutique group)
Includes 5 Kempinski "Partner Hotels" (name ends with "(Kempinski Partner Hotel)") and Barbaros Reserve Residences.

### Mandarin Oriental (53 pins — pink, Boutique group)
Coming-soon/reopening properties have "(coming soon)" or "(reopening)" in the name.

### Omni (54 pins — pink, Boutique group)
Two future hotels named "(opening late 2027)" / "(opening late 2028)".

### Aman (35), Auberge (39), Belmond (27), Loews (26), Nobu (36), Oberoi (33), Rosewood (47) — pink, Boutique group
Added from `Luxury_Hotel_Locations (1).xlsx`. That batch had no URLs or coordinates, so all have `url: null` and estimated coordinates. Future hotels are named "(coming soon)".
Deliberately NOT added (moving properties, like the Ritz-Carlton yachts): Belmond Venice Simplon-Orient-Express, Eastern & Oriental Express, Royal Scotsman; Oberoi Zahra and Oberoi Philae Nile cruisers.
Not added pending a location from the owner: Loews "Americana by Loews Hotels", Auberge "Sleeping Indian Lodge", Belmond "Villa Margherita".
Belmond Romazzino and Rosewood Schloss Fuschl were previously (wrongly) listed as Luxury Collection and are now under their correct brands.

### 17 more Boutique brands (188 pins) from `Luxury_Hotel_Locations (2).xlsx`
1 Hotels (16), Airelles (6), Bulgari (9), Capella (10), Cheval Blanc (6), Corinthia (10), Dorchester (10), Firmdale (11), Langham (18), Maybourne (6), Montage/Pendry (14), Nayara (6), Oetker (12), Peninsula (12), Red Carnation (14), Rocco Forte (14), Singita (14). No URLs or coordinates in the source, so `url: null` and estimated coordinates.
Not added: "Airelles Le Grand Contrôle" (duplicate of Airelles Château de Versailles), Singita "Explore Mobile Tented Camp" (mobile), and 4 Red Carnation rows the spreadsheet flags as "affiliation needs verification" (The Imperial Torquay, Summer Lodge, Mont Rochelle, Hotel Lord Byron).
Possible data issue to check: The Greenwich Hotel and The Mercer (New York) are listed under Firmdale in the source but are not usually Firmdale properties.

## Collections status
- **FHR — done (Dec 2026).** Source: Amex's full directory page (3,429 hotels = 1,949 FHR + 1,480 The Hotel Collection), saved by the owner and parsed. 968 FHR hotels matched to the map (name + location + brand-aware matching; ambiguous cases resolved by hand). Amex coordinates replaced estimated ones for all 1,380 matched hotels (FHR + Hotel Collection).
- The 971 FHR hotels NOT on the map are on the sheet tab **"Suggested additions"** (owner marks Add? Y/N). 67 belong to brands already on the map (likely gaps), 246 to brands not on the map (W, Shangri-La, Anantara, One&Only, Taj, Jumeirah…), 658 independent / membership-only.
- Amex labels also gave partial LHW / SLH / Relais & Châteaux / Preferred membership for matched hotels — NOT complete lists.
- **PHR is assumed to mean Preferred Hotels & Resorts** (not an Amex program). Amex's second program is "The Hotel Collection" (THC), which is not tracked as a collection.
- **LHW — done (Dec 2026).** Source: lhw.com "Browse by List" region pages (13 regions, 474 hotels), saved by the owner and parsed. LHW is treated as authoritative for the LHW column (Amex's LHW labels were overridden where LHW's own list disagreed). 18 LHW hotels are on the map; 260 were already FHR suggestions (now flagged LHW too); 196 LHW-only hotels were added to "Suggested addition" with LHW page + address but NO coordinates (to be geocoded only if the owner decides to add them).
- The suggestions tab is named **"Suggested addition"** (owner renamed it) and has an owner-built **Analysis** tab that references it. Keep its existing columns in place; new columns go at the end ("LHW page", "LHW address", "Number of lists" = COUNTIF of FHR..PHR = "Y").
- Updating the Google Sheet: send single-tab .xlsx files; owner imports each with File → Import → Upload → "Replace current sheet" while on that tab (keeps the tab, its published CSV link, and the Analysis formulas). Never ask the owner to replace the whole spreadsheet — that would change tab IDs and break the site's data link.
- **SLH — done (Dec 2026).** Source: owner's saved slh.com "Explore Hotels" page (all 743 hotels; slh.com/explore-hotels is robots-blocked for tools, country pages only show samples). 4 SLH hotels are on the map (Nobu Ibiza Bay, Marbella, Marrakech, Warsaw — already marked); 52 matched existing suggestions; 687 SLH-only hotels added to "Suggested addition" with an "SLH page" column (no coordinates). Hemingways Nairobi lost its Amex-derived SLH mark (not on SLH's list).
- From SLH on, tab updates are delivered as **CSV** (Google only offers "Replace current sheet" for CSV, not .xlsx). Owner's Analysis formulas export as e.g. `B2:B60` but are open-ended in Google.
- **Delivery workflow (owner's choice, Dec 2026):** one CSV per tab — `Locations.csv`, `Suggested addition.csv`, `Analysis.csv` — each imported onto its own tab with "Replace current sheet", plus an updated `CLAUDE.md` for the repo (GitHub Desktop). The Analysis CSV must use **Google-native formulas with open-ended ranges** (`'Suggested addition'!J2:J`, `SORTN`, `QUERY`, `COUNTUNIQUE`) — never the `__xludf.DUMMYFUNCTION(...)` wrappers that appear when the sheet is exported to .xlsx; those break on CSV import. A CSV carries no formatting, so re-apply bold/merges on Analysis if they don't survive the import.
- **Relais & Châteaux — done (Dec 2026).** Source: relaischateaux.com/us/site-map/etablissements/ (one page listing every property by country; saved by owner as "HTML Only"). 543 properties → 68 restaurant-only members removed at the owner's request (e.g. Daniel, Eleven Madison Park, Le Taillevent, Pujol — judged by hand, since many R&C "restaurants" are small hotels) and 6 ships removed (3 Le Ponant yachts, Delfin Amazon Cruises, Ecoventura Galápagos, Nile Canopus) → 469 hotels. 2 on the map (Auberge du Soleil, Nayara Springs — already marked); 79 matched existing suggestions; 388 R&C-only hotels added with an "R&C page" column. R&C's list gives country only (no city), so new rows' Location is just the country.
- **Preferred Hotels & Resorts (PHR) — done (Dec 2026).** Source: preferredhotels.com/directory (one page, ~676 hotels with city and room counts; saved by owner). 5 Mazaj Nile boats removed → 671. 12 on the map (the Montage & Pendry hotels + Nobu Los Cabos; matched by exact name); 135 matched existing suggestions (accepted only where the city agreed, plus hand-checked pairs — sister hotels like the Leela group otherwise steal matches); 524 PHR-only hotels added with "PHR page" and "PHR rooms" columns. Lefay Dolomiti / Lago di Garda and Nobu Hotel New Orleans lost their Amex-derived PHR marks (not on Preferred's list). Preferred is broader/less exclusive than the other lists (many large convention hotels).
- **The Edit (Chase) — done (Dec 2026).** Chase's list is behind a login, so the source is unspentcredits.com (third-party tracker, all 1,557 Edit hotels, list dated 2026-12-01; owner saved its 5 region pages). Matching checked every candidate in the country and required the town or a distinctive name word to agree (brand words like "Rocco Forte" don't count). 716 Edit hotels are on the map (Locations "The Edit" = Y); 520 matched existing suggestions; 321 Edit-only hotels added (40 belong to brands already on the map). No per-hotel links (the source has none).
- **Current column layout (owner's choice, Dec 2026):** collection columns in BOTH tabs run The Edit, Forbes, FHR, PHR, SLH, LHW, R&C, **Michelin** (Locations: J:Q, then Parent group in R; Suggested addition: J:Q, then Amex page in R). "Relais & Châteaux" was renamed **"R&C"** — index.html's COLL_COLS accepts either header. "Number of lists" = COUNTIF(J:Q,"Y") and so counts Forbes and Michelin as lists. Suggested addition's last column is "Michelin Keys page" (AB). Card Member Favorite was dropped. Always read the owner's current headers before writing a CSV.
- **Forbes Travel Guide — done (Dec 2026).** Source: forbestravelguide.com/award-winners (2026 Star Awards; the page embeds structured data listing every winner with rating + city). 1,720 rated hotels (343 Five-Star, 703 Four-Star, 674 Recommended). Two columns in both tabs: **Forbes** = "Y" if rated (counts toward Number of lists) and **Rating** = Five-Star / Four-Star / Recommended / NA. When one sheet row covers several separately rated lodges (e.g. Nemacolin), it gets the highest rating. After a second pass (country spellings like 'St Kitts & Nevis', 'Virgin Islands (US)', 'Ecudaor'; renamed properties like Capella at Galaxy Macau = Capella Macau), 867 map hotels and 576 existing suggestions are rated, and the remaining 261 Forbes-only hotels (34 Five-Star, 88 Four-Star, 139 Recommended) were added to Suggested addition (Source = 'Forbes Travel Guide 2026 Star Awards'). Suggested addition now has 3,348 rows. Forbes lists 1,720 unique hotels (its press release says 1,730 — tier totals likely double-count a few). Only fold several Forbes entries into one row when they are genuinely one property (Wynn + Encore, Nemacolin's lodges, Okura Heritage Wing); sister hotels in the same resort area (e.g. Atlantis The Palm vs The Royal, Maldives resorts) must NOT share a row. Planned: replace the map's unused Stars filter with a Forbes Rating filter.
- **Michelin Keys — done (Dec 2026).** One column, **Michelin** = "Y" for BOTH Three Keys and Two Keys (owner's choice — no separate key-level column). The key level is recorded in Suggested addition's Source text ("Three MICHELIN Keys (threekeyhotels.com), Dec 2026" / "Two MICHELIN Keys (hotelplease.co), Dec 2026") and the source page in "Michelin Keys page". Locations has the Michelin flag only.
  - **Three Keys:** source threekeyhotels.com/hotels/ (155 hotels; each hotel page has JSON-LD with coordinates). 69 on the map, 77 matched existing suggestions (Fogo Island Inn and SingleThread each had two suggestion rows — both flagged; The Whitby is in both tabs — both flagged), 12 added. Judgment calls: map's "Four Seasons Paris" = George V, "Four Seasons Taormina" = San Domenico Palace; "Hotel Castello di Reschio" = Reschio Hotel.
  - **Two Keys:** source hotelplease.co/two-key-hotels (647 hotels in 92 countries; the list page only names them — coordinates, locality and brand come from each hotel's own page, which rate-limits, so fetch slowly). 248 on the map, 278 suggestion rows flagged, 122 added with coordinates (Type/Brand set from the source's brand; Rosewood Guangzhou and One&Only Nyungwe House are brands already on the map → candidates for Locations). No hotel is both Two and Three Keys.
  - Matching: coordinates within ~0.5 km plus a shared distinctive name word, or an exact name in the same country. Generic words (Château, Ranch, Palace, Grand, Schlosshotel…) and city names must NOT count as shared words — they produced false matches (Chateau Marmont→Chateau Elan, Schlosshotel Berlin→Schlosshotel Kronberg, Four Seasons Milano→Armani Hotel Milano). Brand words must agree (Rosewood Guangzhou ≠ Four Seasons Guangzhou). Renamed/variant matches accepted by hand: Shanghai Jianyeli Capella = Capella Shanghai, The Surrey = Corinthia New York, Amankora Paro = Amankora, Singita Kwitonda & Kataza House = Singita Kataza House.
  - Map pins the Michelin coordinates suggest are off (Locations rows): Six Senses Southern Dunes (~340 km), Six Senses Fort Barwara (~100 km), Banyan Tree Lang Co (~18 km), Amanera (~13 km), Raffles Al Areen (~8 km). The Oberoi Vindhyavilas is labelled "(coming soon)" on the map but Michelin lists it as open.
  - Open question: One&Only Nyungwe House (new row) may be the same property as the existing suggestion "Nyungwe Tea Forest Resort".
  - On the site since Dec 2026: Michelin and Forbes are Collections filters (see UI Features).
  - Suggested addition now has 3,288 rows.
- **All six collections are now loaded** (plus Forbes and Michelin). Next: owner reviews Suggested addition (Add? Y/N); approved hotels get coordinates and move to Locations in one batch.

## Master spreadsheet
`Luxury_Hotel_Locations.xlsx` (sheet "Locations", 23 columns) now holds EVERY hotel: 2,491 rows = all 2,477 map hotels + 14 rows deliberately not on the map (Notes say "Not on map: <reason>").
- `Chain` (column B) = Accor | Hyatt | Hilton | IHG | Marriott | Boutique — same values as the map's `chain` field. All non-chain brands are simply "Boutique" (including Bulgari, even though Marriott owns it).
- `Brand` = the actual brand (e.g. "The Ritz-Carlton", "Curio Collection", "Kempinski"); `Parent group` = the company (e.g. "Marriott International"). `Parent group` keeps the actual owning company (e.g. LVMH, Aman Group) for reference.
- `Location / property` matches the map's hotel `name` exactly for all 2,477 mapped hotels; coordinates match too.
- `Notes` records provenance (official directory / verified list / general knowledge / estimated coordinates / no URL). `Last verified` is only filled where a list was actually checked.
- Collection columns (The Edit, FHR, PHR, LHW, SLH, Relais & Châteaux), Hotel type, and most Rooms / Year opened / Year renovated are still empty.
- Plan: make this sheet the single source of truth and generate the map's data from it.

Kempinski, Mandarin Oriental and Omni came from the owner's spreadsheet `Luxury_Hotel_Locations.xlsx`, which has official property URLs. Coordinates are estimates.

## UI Features
- **Top bar**: Logo, search box, nav links in this order: Hotel of the Day, Blog, Brands, Leaderboard (all placeholders, `href="#"`), Log In button, dark mode toggle
- **Region chips** (below top bar): All regions + 8 individual regions. Each shows hotels whose `region` exactly matches the chip label.
- **Left sidebar filters**:
  - **Chains**: Accor, Hyatt, Hilton, IHG, Marriott, Boutique (`id="ch-xx"`). A chain checkbox turns all its brands on/off; it shows a partial state when only some of its brands are on.
  - **Collections**, in this order (owner's choice): Michelin, Forbes, Edit, FHR, PHR, LHW, SLH, R&C (`id="c-..."`, `value` = the filter value in `COLL_COLS`). Checking one or more shows hotels in ANY checked collection (`h.collections`). Michelin = Two or Three Keys; Forbes = any Forbes rating (Five-Star, Four-Star or Recommended). To add a collection: add a sheet column, a `COLL_COLS` entry, and a checkbox.
  - Fixed Dec 2026: the R&C filter had matched nothing since the sheet column was renamed from "Relais & Châteaux" to "R&C" (COLL_COLS only knew the old header).
  - **Brands**: all 56 brands A–Z (`id="b-NN"`, `data-chain`). The map filters on brands; chains are bulk toggles. No brands checked = no hotels shown.
  - Size (<50, 50–150, 151–400, 400+ rooms)
  - Stars (5, 4.5, 4) — not yet wired
  - Amenities (Beach, Golf, Spa, Ski)
- **Right panel**: Hotel list cards showing name, city·region, amenity tags, Rooms | Opened | Renovated
- **Map pins**: Colored circles, click to open popup with hotel details and link. The "View hotel ↗" button only appears when `url` is not null.
- **Dark mode**: Fully styled, toggled via ☽/○ button. Also swaps the map tiles between CARTO light (`lightTiles`) and dark (`darkTiles`) layers.

---

## Key Conventions & Rules
1. **Always include Coming Soon properties** — if a brand page lists upcoming hotels, add them with `opened: null` or the expected year
2. **No duplicates** — check existing entries before adding; deduplication matters especially for China-heavy brands
3. **Unbound Collection suffix** — all Unbound Collection hotels must have `" - Unbound"` appended to their name
4. **Vignette Collection suffix** — all Vignette Collection hotels must have `", Vignette Collection"` appended to their name
5. **Coordinates** — use accurate lat/lng; for island/resort properties be precise, not just city center
6. **URL format** — use the direct hotel page URL, not a search results page. If no reliable direct URL is available, use `null` rather than guessing (the popup hides the button)
7. **Null vs omit** — always include all fields; use `null` for unknown values, never omit a field
8. **JS comments** — do NOT add `//` comments inside the FS array; they break JSON-adjacent parsing in some contexts
9. **Array integrity** — the last entry must end with `}` (no trailing comma), followed by `\n];` — always verify after edits
10. **Verify against official lists** — brand sites often load their hotel lists in the browser, so they may not be readable by fetching. When that happens, ask for screenshots of each region's list and reconcile region by region against the site's own counts.

---

## How to Add a New Brand
1. Add a new color entry to `BRAND_COLOR` in the JS (or reuse an existing `brand` value)
2. Fetch the full hotel list from the brand's official website
3. Include all open + coming soon properties
4. Append entries to the `FS` array before the closing `];`
5. Verify total count matches expected brand portfolio size
6. Commit and push

---

## Deployment
- Hosted on GitHub Pages. The owner uses **GitHub Desktop** with a cloned copy of the repo: replace files in the cloned folder → Commit to main → Push origin. Site updates in ~60 seconds.
- Data changes need no deploy at all — edit the Google Sheet.
- No build step, no dependencies to install.

---

## Session History Summary
This project was built over multiple chat sessions. The data was populated brand by brand:
- Four Seasons (full global)
- Hyatt: Standard, Thompson, Alila, Andaz, Park Hyatt, Unbound Collection, Grand Hyatt
- Hilton: Signia, LXR, Waldorf Astoria, Conrad, Canopy
- Marriott: EDITION, St. Regis
- IHG: Regent, Vignette, Six Senses, Kimpton
- Accor: Raffles, Banyan Tree, Emblems Collection, Fairmont
- IHG: InterContinental (229, from IHG's official InterContinental directory)
- Marriott: Ritz-Carlton (incl. Reserves), JW Marriott, Luxury Collection
- Map fix: added CARTO API key to tile URLs; dark mode now swaps to dark tiles

## Data Quality Status (to-do)
- **Luxury Collection** — verified hotel-by-hotel against Marriott's region lists (matches 144).
- **InterContinental** — names and URLs from IHG's official directory. That directory lists ~229, not the commonly quoted 244; the difference is likely pipeline/coming-soon hotels, which are not yet added.
- **Ritz-Carlton & JW Marriott** — compiled from general knowledge, NOT verified against an official list. Recent openings may be missing and a few may have closed or rebranded. Verify next, the same way as Luxury Collection.
- **URLs** — all 381 Marriott entries above (Ritz-Carlton, JW Marriott, Luxury Collection) have `url: null`. Fill in from marriott.com hotel pages.
- **Coordinates** — InterContinental and Marriott-brand coordinates are estimates. City hotels are close, but some remote resorts (China, Saudi Arabia, Kenya, India) may be off.
- **Rooms / opened** — `null` for all InterContinental and Marriott-brand entries added in this round, so they're excluded from the Size filter.

## Brands Still To Add (potential roadmap)
- Marriott: W Hotels
- Hyatt: Hyatt Regency (luxury tier), Alila (remaining)
- Accor: Sofitel Legend, Orient Express Hotels
- Independent: Aman Resorts, Rosewood Hotels, Belmond, Oetker Collection, Capella Hotels

## Suggestion clean-up (Dec 2026)
- Reviewed every "Brand already on your map" suggestion against the map: 33 were duplicates of map hotels under other names (e.g. "Thompson Nashville, by Hyatt", "The Surrey, A Corinthia Hotel" = Corinthia New York). Their collection marks (FHR, The Edit, Forbes) and Rating were copied onto the map row, then the suggestion rows were deleted. 7 "Residences" rows attached to mapped hotels were deleted outright. 12 wrong brand labels fixed (e.g. L'Auberge de Sedona isn't Auberge Resorts; Patina is Capella's sister brand; SO/ is separate from Sofitel). Duplicate Auberge Saint-Antoine rows merged.
- Map fixes: Maison Métier moved from New York City to New Orleans (estimated coordinates); Le Guanahani renamed "Airelles Le Guanahani" (brand Airelles, was Rosewood).
- Known gap: the Oberoi brand list is missing its flagships (Amarvilas, Rajvilas, The Oberoi Mumbai) — they are in suggestions.
- **Brand-gap batch added to the map (Dec 2026):** 64 suggestions from brands already on the map were moved from "Suggested addition" into Locations (map now 2,541 hotels). Coordinates: Amex directory where available, otherwise estimated (noted per row). Held back: "Belmond Safaris" (umbrella name, not a hotel). Owner confirmed: Conrad Centennial Singapore was renamed Conrad Singapore Marina Bay (map row renamed, suggestion merged in); Regent Porto Montenegro left IHG and is now The Quince — removed from the map and kept in suggestions as an independent (with the map row's marks merged in); Angsana Corfu and Hacienda Xcanatun relabeled as brand "Angsana" (Banyan Tree's sister brand, not Banyan Tree). New rows have no Amenities or official page yet.
- **Six new boutique brands (owner-added, Dec 2026):** The Set (18), Noble House (26), Jumeirah (23), One&Only (13), Barrière (21, incl. the Fouquet's hotels), COMO (19), 120 rows in all, Chain = Boutique. Check pass: no duplicates of existing map rows; 28 rows that had no coordinates got approximate ones from their addresses (noted per row, verify pins); regions corrected to the owner's scheme (Mexico and Caribbean → Central America, Morocco → Europe, Indonesia and Philippines → Oceania; "Caribbean" is not a valid region); Jumeirah Lake Como is marked "(coming soon)" / Future; unrated rows set Rating = NA; Marquesa Hotel picked up The Edit from its leftover suggestion row ("Marquesa Key West", deleted). Map now 2,660 hotels. Known gaps: One&Only Desaru Coast (Malaysia) is not on the map; Hotel Esencia (a Set Collection member) is still a suggestion. Conservatorium and Lutetia (Set founding members) stay under Mandarin Oriental.