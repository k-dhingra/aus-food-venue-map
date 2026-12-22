# Food venues in Australia

An interactive map of **233,647** public-facing food and hospitality venues across Australia's eight states and territories (snapshot: 22 December 2026).

**Live map:** https://k-dhingra.github.io/aus-food-venue-map/

## Snapshot summary (22 Dec 2026)

- **Total venues:** 233,647 (supermarkets and grocery stores excluded)
- **Likely trading:** 170,466
- **Not confirmed:** 37,597
- **Likely closed:** 25,584
- **Council verified:** 10,867 across 17 local council registers (10,682 active, 185 closed)

## How it works

Built with the same deck.gl dark vector basemap, typography (Sentient, Inter, Plex Mono), and binary gzipped tile architecture as [aus-household-map](https://github.com/k-dhingra/aus-household-map):

- All 233,647 venue positions and status/class attributes load in a single compact gzipped binary (data/venues.bin) and render via WebGL at 60 FPS on desktop and mobile.
- Venue metadata (name, address, LGA, council provenance, and data sources) is spatially bucketed into 256 small gzipped tiles (t/m/*.bin) fetched lazily on tap/hover or when zoomed in.
- The Australian vector basemap (b/*.bin) loads simplified geometry first and upgrades to full resolution on zoom.

## Data sources

Sources are also listed in the map itself: click the up-arrow button in the bottom-left corner.

- **National:** Overture Maps Foundation, OpenStreetMap contributors (ODbL), Foursquare OS Places, All The Places, Geoscape G-NAF, ABS ASGS 2021 (CC BY 4.0), ABR, public chain locators, and shopping centre directories.
- **State & Council registers:** Liquor & Gaming NSW, SA Liquor Licensing Register, NT Liquor Register, Brisbane City Council (Eat Safe), Logan City Council (Eat Safe), City of Vincent (WA), City of Fremantle (WA), City of Kalamunda (WA), Burnie City Council (TAS), Ipswich City Council (QLD), Waverley Council (NSW), City of Canada Bay (NSW), Glen Innes Severn Council (NSW), Cootamundra-Gundagai Regional Council (NSW), Temora Shire Council (NSW), Shire of Peppermint Grove (WA), Richmond Shire Council (QLD), Shire of Mukinbudin (WA), and Northern Beaches Council (NSW).
