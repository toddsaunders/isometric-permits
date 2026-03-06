# NYC Permit Pulse Pro: CRE Developer Intelligence Platform

## Product Requirements Document

**Version:** 1.0
**Date:** March 5, 2026
**Status:** Draft

---

## Table of Contents

1. [Product Vision and Goals](#1-product-vision-and-goals)
2. [Target User Personas](#2-target-user-personas)
3. [Core Features](#3-core-features)
4. [Data Sources and Integration Plan](#4-data-sources-and-integration-plan)
5. [User Flows](#5-user-flows)
6. [Technical Considerations](#6-technical-considerations)
7. [Success Metrics](#7-success-metrics)
8. [Competitive Landscape](#8-competitive-landscape)

---

## 1. Product Vision and Goals

### Vision

Transform NYC Permit Pulse from a beautiful open-source permit visualization into the definitive real-time intelligence platform for commercial real estate developers operating in New York City. Where the current product answers "what permits were filed recently?", the pro product answers "where should I build next, what is my competition doing, and what does the regulatory landscape look like for my target site?"

### Strategic Goals

1. **Reduce site selection research time by 80%.** A CRE developer currently spends 10-20 hours per potential site assembling data from ZoLa, ACRIS, DOB BIS, HPD, and tax records into spreadsheets. This platform consolidates every relevant public dataset into a single spatial interface.

2. **Surface opportunities before competitors see them.** By correlating permit filings, property sales, rezoning activity, and demolition permits, the platform can identify neighborhoods entering development cycles days or weeks before they show up in traditional deal flow.

3. **Eliminate due diligence surprises.** Violations, complaints, environmental designations, landmark restrictions, and flood zones are scattered across a dozen city databases. Surfacing them in a unified parcel view prevents costly discoveries late in the deal process.

4. **Build a defensible data product.** The combination of real-time permit data, historical analysis, and enriched parcel intelligence creates a dataset that is more valuable than any single public source alone.

### Product Principles

- **Parcel is the atomic unit.** Every feature orbits the BBL (Borough-Block-Lot). When a developer clicks a site, they should see everything the city knows about it.
- **Signal over noise.** CRE developers do not need to see every plumbing permit. They need new buildings, demolitions, large alterations, rezonings, and sales. The default view should be tuned for deal-relevant activity.
- **Speed of insight.** The interface must load fast, filter fast, and answer questions in seconds -- not minutes of clicking between city websites.
- **Trust the data.** Every data point must link back to its authoritative source. No black boxes. Users must be able to verify anything they see.

---

## 2. Target User Personas

### Persona 1: The Ground-Up Developer

**Name:** Marcus Chen
**Title:** Principal, Apex Development Group
**Company size:** 8-person shop, $50-150M active pipeline
**Experience:** 15 years in NYC CRE

**Daily workflow:**
- Reviews new building and demolition filings daily to track competitor activity
- Scouts 3-5 potential sites per month, spending 2-3 hours per site assembling zoning, sales history, violations, and ownership data
- Monitors 2-3 target neighborhoods for early signs of development momentum (demo permits clustering, rezoning applications, property flips)
- Runs pro formas on potential acquisitions -- needs FAR, lot area, zoning, and comparable sale prices

**Pain points:**
- "I check ZoLa, ACRIS, DOB BIS, and HPD separately for every site. It takes forever."
- "By the time I see a competitor's new building filing, they already have the site tied up. I need earlier signals."
- "I missed an E-designation on a site last year. Cost us $400K in remediation we didn't budget for."

**Willingness to pay:** $300-500/month. Currently pays for CoStar ($500+/mo) and Reonomy ($200+/mo) but finds them weak on NYC-specific regulatory data.

### Persona 2: The Institutional Acquisitions Analyst

**Name:** Sarah Okafor
**Title:** VP of Acquisitions, Meridian Capital Partners
**Company size:** 40-person institutional fund, $500M+ AUM
**Experience:** 8 years in CRE finance

**Daily workflow:**
- Evaluates 10-20 deal packages per week -- needs fast due diligence on each site
- Builds investment committee memos requiring zoning analysis, violation history, tenant/HPD status, and comp sales
- Monitors portfolio properties for nearby construction that could affect value (new competitive supply, infrastructure improvements, nuisance construction)
- Tracks market-level trends: which neighborhoods are heating up, where is capital flowing

**Pain points:**
- "Our analysts spend 30% of their time pulling public records that should be in one place."
- "I need to know within 24 hours if someone files a new building permit near one of our assets."
- "We got burned on an acquisition where HPD violations were worse than disclosed. We should have caught that ourselves."

**Willingness to pay:** $500-1000/month per seat. Values time savings for junior analysts and risk reduction on acquisitions.

### Persona 3: The Neighborhood Specialist

**Name:** David Reyes
**Title:** Managing Partner, BK Urban Development
**Company size:** 3-person team, $10-30M active pipeline
**Experience:** 20 years, exclusively Brooklyn and Queens

**Daily workflow:**
- Deep knowledge of 5-10 neighborhoods -- wants to be the first to know about any activity in his territory
- Buys distressed or underutilized properties, navigates complex zoning to maximize buildable area
- Manages relationships with community boards -- needs to understand local sentiment and upcoming land use actions
- Tracks ownership patterns to identify sellers before properties hit the market

**Pain points:**
- "I know my neighborhoods better than anyone, but I still miss things. A demo permit three blocks away that I should have known about."
- "I need to track specific owners across multiple properties. When one of my target owners pulls permits or gets violations, that's a signal they might sell."
- "Rezoning rumors travel by word of mouth. I want data, not gossip."

**Willingness to pay:** $200-400/month. Price-sensitive but loyal if the tool covers his specific territory deeply.

### Persona 4: The Zoning and Land Use Consultant

**Name:** Rachel Kim
**Title:** Director, Urban Advisory Group
**Company size:** 12-person consulting firm
**Experience:** 10 years in land use planning

**Daily workflow:**
- Advises developers on zoning feasibility, ULURP applications, and variance requests
- Needs to quickly assess what is buildable on any lot: FAR, use groups, height limits, setbacks
- Tracks zoning map amendments and special permits across the city
- Prepares environmental and land use impact analyses

**Pain points:**
- "ZoLa is good but slow, and it doesn't show me permit history or sales data alongside zoning."
- "I need to see what has actually been built nearby to understand precedent and community board disposition."
- "My clients ask me 'what else is being built in this area?' and I have to manually search DOB filings."

**Willingness to pay:** $300-500/month. Would pay more for exportable reports she can include in client deliverables.

---

## 3. Core Features

### P0 -- Must Have for Launch

#### 3.1 Enriched Parcel View (The "Site Report")

**Problem:** Developers click a site and want to see everything the city knows about it. Today this requires visiting 5-8 different city websites.

**Solution:** When a user clicks any permit marker or searches for an address/BBL, open a comprehensive parcel detail panel that aggregates data from multiple NYC Open Data sources.

**User Story:**
As a CRE developer evaluating a potential site, I want to see all public data about a parcel in one view so that I can assess feasibility without leaving the platform.

**Acceptance Criteria:**
- [ ] Given a user clicks a permit marker, when the detail panel opens, then it shows parcel-level data grouped into tabs or sections: Zoning, Permits, Violations, Sales, Ownership
- [ ] Given a BBL is available on the permit record, when the panel loads, then it fetches and displays MapPLUTO data: zoning district, FAR (residential/commercial/facility), lot area in sq ft, building class, year built, number of floors, total units, assessed land value, assessed total value
- [ ] Given a BBL is available, when the panel loads, then it fetches and displays DOB violation history (dataset 3h2n-5cm9) with open vs. dismissed counts and most recent violation details
- [ ] Given a BBL is available, when the panel loads, then it fetches and displays DOB complaint history (dataset eabe-havv) with complaint category and disposition
- [ ] Given a BBL is available, when the panel loads, then it fetches and displays recent ACRIS sales/transfer records (dataset bnx9-e6tj) with document type, date, and amount
- [ ] Given a BBL is available, when the panel loads, then it displays a "buildable analysis" showing: max FAR, current built FAR, unused FAR (air rights), and estimated buildable square footage remaining
- [ ] Given all data is loaded, then every data point includes a link to its authoritative source (DOB BIS, ZoLa, ACRIS portal)
- [ ] Edge case: If MapPLUTO data is unavailable for a BBL (e.g., unmapped lot), show a clear "Data not available" state with a link to manually check ZoLa
- [ ] Edge case: If ACRIS returns no results, show "No recorded transactions" rather than an empty section

#### 3.2 Development Activity Heatmap

**Problem:** Developers need to quickly identify which neighborhoods have the most new development activity to spot emerging markets.

**Solution:** A toggleable heatmap layer that visualizes permit filing density, with weighting by permit significance (new building permits weighted 10x vs. plumbing permits).

**User Story:**
As a CRE developer scouting for new markets, I want to see a heatmap of development intensity across the city so that I can identify neighborhoods with increasing activity.

**Acceptance Criteria:**
- [ ] Given the heatmap layer is enabled, when the map renders, then it displays a continuous color gradient (cool-to-hot) based on weighted permit density within a configurable radius
- [ ] Given the heatmap is active, when the user adjusts the date range filter, then the heatmap updates to reflect only permits within that range
- [ ] Given a user wants to compare time periods, when they select "compare mode," then the map shows side-by-side or overlay heatmaps for two date ranges with a delta visualization (areas getting hotter vs. cooler)
- [ ] Weighting: NB=10, DM=8, GC(large alteration)=5, FND/STR=4, all others=1
- [ ] Heatmap radius is zoom-dependent: wider at low zoom, tighter at high zoom

#### 3.3 Advanced Filtering and Search

**Problem:** The current filter set (permit type, borough, date range) is too coarse for CRE use cases. Developers need to filter by cost threshold, owner name, specific blocks, and more.

**Solution:** Expand the filter system with CRE-relevant dimensions.

**User Story:**
As a CRE developer, I want to filter permits by estimated cost above $1M so that I can focus on significant projects rather than minor renovations.

**Acceptance Criteria:**
- [ ] Given filter panel is open, when the user sets a minimum estimated cost, then only permits at or above that threshold are displayed
- [ ] Given filter panel is open, when the user enters an owner name (partial match), then only permits filed by that owner across all their properties are displayed
- [ ] Given filter panel is open, when the user enters a contractor/applicant name, then only permits filed by that contractor are displayed
- [ ] Given filter panel is open, when the user specifies a community board number, then only permits within that CB are displayed
- [ ] Given filter panel is open, when the user draws a polygon on the map, then only permits within that polygon are displayed
- [ ] Given any filter combination, when the user clicks "Save View," then the filter state is persisted and accessible from a saved views dropdown
- [ ] Given any filter combination, when the user clicks "Export CSV," then a CSV of matching permits is downloaded

#### 3.4 Zoning Overlay Layer

**Problem:** Zoning is the single most important factor in CRE site selection. Currently developers must cross-reference permits against ZoLa manually.

**Solution:** A toggleable map layer that renders zoning district boundaries with color-coding by use group (residential, commercial, manufacturing, mixed).

**User Story:**
As a CRE developer, I want to see zoning districts on the map alongside permit activity so that I can understand what is buildable in areas with high development momentum.

**Acceptance Criteria:**
- [ ] Given the zoning layer is enabled on the /map view, when the map renders, then zoning district boundaries are drawn as semi-transparent polygons color-coded by primary use group
- [ ] Given the zoning layer is visible, when the user hovers over a zone, then a tooltip shows: district name (e.g., R8A, C6-4), max FAR, max building height, permitted uses summary
- [ ] Given the zoning layer is visible, when the user clicks a zone polygon, then a panel shows detailed zoning parameters including all applicable FAR bonuses (inclusionary housing, transit, etc.)
- [ ] Given the data source, zoning polygons are sourced from MapPLUTO lot-level zoning or DCP zoning shapefiles served as vector tiles
- [ ] Performance: Zoning polygons must render without blocking permit layer interaction. Use simplification at low zoom levels.

#### 3.5 Alerts and Monitoring

**Problem:** CRE developers need to know about new filings in their target areas within hours, not days. They currently check DOB manually or rely on word of mouth.

**Solution:** A notification system that alerts users when new permit activity matches their saved criteria.

**User Story:**
As a CRE developer focused on Williamsburg, I want to receive a daily email when new building or demolition permits are filed in my target area so that I can respond to competitive activity immediately.

**Acceptance Criteria:**
- [ ] Given a user has created a saved view with filters, when they enable alerts on that view, then they receive a daily digest email listing new permits matching those filters since the last digest
- [ ] Given a user has enabled alerts, when a new building (NB) or demolition (DM) permit appears in their monitored area, then they receive a push notification (browser notification + optional email) within 4 hours of the data appearing in NYC Open Data
- [ ] Given a user receives an alert, when they click the alert, then they are taken directly to the permit on the map with the detail panel open
- [ ] Given a user has multiple saved views with alerts, when they open the alerts panel, then they see a unified feed of all recent alert matches sorted by recency
- [ ] Alert configuration options: frequency (real-time, daily digest, weekly digest), channels (email, browser push, Slack webhook), permit types to include

### P1 -- High Value, Build After Launch

#### 3.6 Property Sales and Transaction Overlay

**Problem:** Tracking property sales is critical for understanding market pricing, identifying motivated sellers, and spotting land assemblages. ACRIS data is public but painful to query.

**Solution:** A map layer showing recent property sales with transaction details, filterable by date, price, and property type.

**User Story:**
As a CRE developer, I want to see recent property sales on the map alongside permit activity so that I can identify areas where properties are trading and correlate sales with development activity.

**Acceptance Criteria:**
- [ ] Given the sales layer is enabled, when the map renders, then recent property transfers (deed recordings from ACRIS, dataset bnx9-e6tj) appear as markers with price labels
- [ ] Given a sale marker is clicked, when the detail panel opens, then it shows: sale price, date, buyer, seller, document type (deed, deed of trust), and related mortgage recordings (dataset 8h5j-fqxa)
- [ ] Given the sales layer is active, when the user filters by price range, then only sales within that range are displayed
- [ ] Given multiple sales for the same BBL, when the user views the parcel, then a timeline shows all recorded transactions with price trend
- [ ] Given a sale occurred near a permit filing, when both layers are active, then visual correlation is apparent (developer buys site, files permits shortly after)

#### 3.7 DOB Violation and Complaint Intelligence

**Problem:** Open violations can delay or prevent development. Complaint patterns signal problematic sites or difficult neighbors. This data is buried in DOB BIS.

**Solution:** Aggregate violation and complaint data into the parcel view and provide a neighborhood-level "risk heat" visualization.

**User Story:**
As an acquisitions analyst, I want to see all open DOB violations on a target site before our team makes an offer so that we can accurately price remediation into our pro forma.

**Acceptance Criteria:**
- [ ] Given a parcel is selected, when the violations tab loads, then it shows all DOB violations (dataset 3h2n-5cm9) grouped by status: open, resolved, dismissed
- [ ] Given a violation record, when displayed, then it shows: violation number, date, category, description, penalty amount (if any), and current status
- [ ] Given a parcel is selected, when the complaints tab loads, then it shows all DOB complaints (dataset eabe-havv) with category, status, and disposition
- [ ] Given the violation layer is enabled on the map, when rendered, then parcels with open violations show a risk indicator icon (yellow for 1-3 open violations, red for 4+)
- [ ] Given HPD data is available for residential properties, when the violations tab loads, then HPD maintenance code violations (dataset wvxf-dwi5) are also displayed

#### 3.8 Owner Portfolio Tracking

**Problem:** Developers track competitor activity and potential seller behavior by monitoring specific owners across their portfolios. This currently requires manual ACRIS and DOB searches.

**Solution:** Allow users to search for an owner name and see all their properties, permit activity, violations, and sales on the map simultaneously.

**User Story:**
As a CRE developer, I want to search for a property owner and see all their holdings on the map so that I can understand their portfolio strategy and identify potential acquisition targets.

**Acceptance Criteria:**
- [ ] Given a user searches for an owner name, when results load, then all properties associated with that owner (via DOB permit records and HPD registrations, dataset tesw-yqqr) are highlighted on the map
- [ ] Given an owner portfolio is displayed, when the user views the summary, then it shows: total properties, total assessed value, total open violations, recent permit activity, recent sales
- [ ] Given an owner has multiple properties, when one property shows increasing violations or a demolition filing, then that property is flagged as a potential disposition candidate
- [ ] Given a user wants to monitor an owner, when they click "Watch Owner," then they receive alerts when that owner files permits, receives violations, or records transactions

#### 3.9 Certificate of Occupancy Tracking

**Problem:** A Certificate of Occupancy signals that a project is complete and will soon deliver new supply to the market. This is critical competitive intelligence for developers with projects in the same area.

**Solution:** Add CO data (dataset bs8b-p36w) as a trackable event type, surfaced both on the map and in the alert system.

**User Story:**
As a CRE developer with a project under construction in LIC, I want to know when competing projects in my area receive their COs so that I can adjust my lease-up strategy.

**Acceptance Criteria:**
- [ ] Given the CO layer is enabled, when the map renders, then recent certificates of occupancy appear as a distinct marker type
- [ ] Given a CO marker is clicked, when the detail panel opens, then it shows: address, building type, number of stories, number of units, CO type (temporary vs. final), issue date
- [ ] Given a user has alerts enabled for an area, when a new CO is issued in that area, then the alert fires

#### 3.10 Rezoning and Land Use Action Tracker

**Problem:** Rezoning creates and destroys enormous value. A commercial rezoning can multiply a lot's value overnight. Developers need to track rezoning applications, ULURP certifications, and zoning map amendments.

**Solution:** Overlay zoning map amendments (dataset 6khm-yny4) and integrate with DCP's ULURP tracking.

**User Story:**
As a CRE developer, I want to see active and recent rezonings on the map so that I can identify areas where increased development rights are being created.

**Acceptance Criteria:**
- [ ] Given the rezoning layer is enabled, when the map renders, then recent zoning map amendments appear as polygon overlays showing the affected area
- [ ] Given a rezoning polygon is clicked, when the detail panel opens, then it shows: old zoning, new zoning, effective date, associated ULURP number, and link to DCP project page
- [ ] Given an area is pending rezoning (certified but not yet approved), when displayed, then it is shown with a distinct "pending" visual treatment (dashed border, pulsing animation)
- [ ] Given a user monitors an area, when a rezoning application is filed or certified in that area, then they receive an alert

### P2 -- Valuable, Build When Resources Allow

#### 3.11 Environmental and Regulatory Risk Layer

**Problem:** Environmental contamination (E-designations, brownfield status), flood zone exposure, historic district restrictions, and special purpose district rules can all kill or significantly complicate a deal. This data is scattered.

**Solution:** Overlay layers for environmental and regulatory constraints.

**User Story:**
As a CRE developer performing due diligence, I want to see if a site has any environmental designations, flood zone exposure, or landmark restrictions so that I can identify deal-breaking constraints early.

**Acceptance Criteria:**
- [ ] Given the environmental layer is enabled, when the map renders, then E-designated sites are marked with a hazard indicator
- [ ] Given the flood zone layer is enabled, when the map renders, then FEMA flood zone boundaries (AE, VE, X) are drawn as semi-transparent overlays with color coding by risk level
- [ ] Given the landmarks layer is enabled, when the map renders, then individual landmarks and historic district boundaries are shown, since development in these areas requires LPC approval
- [ ] Given a special purpose district layer is enabled, when the map renders, then SPD boundaries are drawn with tooltips explaining the district's development restrictions
- [ ] Given a parcel is selected, when the risk tab loads, then all applicable overlays are summarized: "This site is in Flood Zone AE, within the East Harlem Special Purpose District, and has no E-designation"

#### 3.12 Comparable Development Analysis

**Problem:** When evaluating a potential project, developers need to understand what similar projects in the area were built, at what scale, and at what cost.

**Solution:** A "Find Comparables" feature that, given a site's zoning and lot size, identifies recently completed projects with similar parameters nearby.

**User Story:**
As a CRE developer, I want to find recently completed projects similar to what I plan to build so that I can benchmark my project's scale, cost, and timeline assumptions.

**Acceptance Criteria:**
- [ ] Given a user selects a parcel and clicks "Find Comps," when the search runs, then it returns recent NB permits within a configurable radius that have similar zoning district and lot area (within 30%)
- [ ] Given comp results are displayed, when the user views them, then each comp shows: address, zoning, lot area, FAR used, estimated cost, filing date, CO date (if issued), and number of floors/units
- [ ] Given comps are found, when displayed on the map, then they are highlighted with a "comp" marker style and connected to the subject site with distance labels

#### 3.13 Transit and Amenity Proximity Scoring

**Problem:** Proximity to transit, retail corridors, parks, and schools affects both site value and project feasibility. Developers currently check this manually via Google Maps.

**Solution:** Overlay MTA subway station locations and compute walk-time isochrones. Optionally integrate amenity data for neighborhood scoring.

**User Story:**
As a CRE developer, I want to see subway station proximity for any site so that I can assess transit access, which affects both zoning bonuses and market demand.

**Acceptance Criteria:**
- [ ] Given the transit layer is enabled, when the map renders, then MTA subway station entrances are shown with route indicators
- [ ] Given a parcel is selected, when the transit section loads, then it shows the nearest subway stations with walking distance and transit lines served
- [ ] Given transit-oriented zoning bonuses exist in certain districts, when the zoning section loads, then applicable bonuses are noted (e.g., "Transit zone -- eligible for inclusionary FAR bonus")

#### 3.14 Market Trend Analytics Dashboard

**Problem:** Developers need to track macro trends -- permit volume over time, average project size by neighborhood, demolition-to-NB conversion rates -- to make strategic bets on markets.

**Solution:** An analytics dashboard with time-series charts built from historical permit data.

**User Story:**
As a CRE developer, I want to see how permit filing volume and average project cost in Bushwick have trended over the past 3 years so that I can decide whether to enter or exit that market.

**Acceptance Criteria:**
- [ ] Given a user opens the analytics dashboard, when they select a neighborhood and date range, then they see: permit volume by type over time (line chart), average estimated cost over time, NB filing count trend
- [ ] Given a user selects two neighborhoods, when they enable comparison mode, then both trend lines are overlaid for direct comparison
- [ ] Given a user views the dashboard, when they see a spike in demolition permits for a neighborhood, then clicking that data point navigates to the map filtered to show those specific permits
- [ ] Charts are exportable as PNG or PDF for use in investment memos

#### 3.15 Exportable Site Reports

**Problem:** Developers need to share site analysis with partners, investors, and lenders. Currently they screenshot multiple websites and paste into PowerPoint.

**Solution:** A "Generate Report" feature that compiles all parcel data into a formatted PDF.

**User Story:**
As an acquisitions analyst, I want to generate a one-page site report PDF for a target parcel so that I can include it in our investment committee memo.

**Acceptance Criteria:**
- [ ] Given a user has a parcel selected with all data loaded, when they click "Generate Report," then a PDF is produced containing: site map screenshot, zoning summary, permit history, violation summary, recent sales, and buildable analysis
- [ ] Given the report is generated, when the user downloads it, then it includes the generation date, data source attributions, and a disclaimer about data currency

---

## 4. Data Sources and Integration Plan

### Primary Data Sources (NYC Open Data / Socrata API)

All datasets below are publicly available via the Socrata Open Data API (SODA) at `data.cityofnewyork.us`. No API key is required for anonymous access (throttled to ~1,000 requests/hour). An app token raises the limit to 40,000 requests/hour and is free to obtain.

| Dataset | Socrata ID | Join Key | Update Frequency | Use In Product |
|---|---|---|---|---|
| DOB NOW: Approved Permits | `rbx6-tga4` | BIN, BBL | Daily | **Already integrated.** Core permit layer |
| DOB NOW: Job Filings | `w9ak-ipjd` | BIN, BBL | Daily | **Already integrated.** NB and DM filings |
| DOB Job Application Filings | `ic3t-wcy2` | BIN, BBL | Daily | Full historical application data, pre-approval pipeline |
| DOB Certificate of Occupancy | `bs8b-p36w` | BIN, BBL | Daily | CO tracking (P1) |
| DOB Violations | `3h2n-5cm9` | BIN, BBL | Daily | Violation intelligence (P1) |
| DOB Complaints | `eabe-havv` | BIN, BBL | Daily | Complaint history (P1) |
| ACRIS Real Property Master | `bnx9-e6tj` | BBL | Daily | Sales and transfers (P1) |
| ACRIS Real Property Legals | `8h5j-fqxa` | Document ID | Daily | Mortgage recordings (P1) |
| MapPLUTO | `rih8-nbsf` | BBL | Annually (DCP release) | Zoning, FAR, lot data (P0) |
| Zoning Map Amendments | `6khm-yny4` | Geography | Quarterly | Rezoning tracker (P1) |
| HPD Violations | `wvxf-dwi5` | BBL | Daily | Residential violation data (P1) |
| HPD Registrations | `tesw-yqqr` | BBL | Daily | Owner/management lookup (P1) |
| Property Assessment (RPAD) | `yjxr-fw8i` | BBL | Annually | Assessed values, tax data (P0) |

### Secondary Data Sources

| Source | Access Method | Use In Product |
|---|---|---|
| MTA Subway Stations | Static GTFS / NYC Open Data | Transit proximity (P2) |
| FEMA Flood Zones | FEMA NFHL WMS/WFS | Flood risk overlay (P2) |
| NYC Landmarks (LPC) | NYC Open Data | Historic district overlay (P2) |
| Special Purpose Districts | DCP GIS / BYTES of the BIG APPLE | Regulatory overlay (P2) |
| E-Designations | OER / NYC Open Data | Environmental risk (P2) |
| Census / ACS | Census API | Demographics for market analysis (P2) |

### Integration Architecture

**Phase 1 (P0 features):** Continue the current client-side Socrata API pattern. The existing proxy architecture (Vite dev server / Vercel rewrites) already handles CORS. Add new proxy routes for each dataset:

```
/api/pluto    -> data.cityofnewyork.us/resource/rih8-nbsf.json
/api/violations -> data.cityofnewyork.us/resource/3h2n-5cm9.json
/api/complaints -> data.cityofnewyork.us/resource/eabe-havv.json
/api/acris    -> data.cityofnewyork.us/resource/bnx9-e6tj.json
/api/coo      -> data.cityofnewyork.us/resource/bs8b-p36w.json
```

Parcel-level data is fetched on demand when a user selects a specific site (keyed by BBL or BIN). This avoids bulk data loading and stays within Socrata's rate limits.

**Phase 2 (P1 features):** Introduce a lightweight backend (Node.js or edge functions on Vercel) for:
- Caching frequently accessed MapPLUTO data (it rarely changes)
- Running scheduled queries for the alert system (daily digest polling)
- Aggregating ACRIS transaction data which requires joining two datasets (Master + Legals)
- Serving pre-computed heatmap tile data

**Phase 3 (P2 features):** Add a PostGIS-backed data warehouse for:
- Historical trend analysis across years of permit data
- Geospatial queries (polygon intersection for flood zones, landmarks, SPDs)
- Pre-computed comparable development indices
- Report generation with server-side rendering

### Data Joining Strategy

The critical join key across NYC datasets is the **BBL** (Borough-Block-Lot), a 10-digit identifier:
- Borough (1 digit): 1=Manhattan, 2=Bronx, 3=Brooklyn, 4=Queens, 5=Staten Island
- Block (5 digits, zero-padded)
- Lot (4 digits, zero-padded)

The current permit data already includes `block`, `lot`, `borough`, and sometimes `bbl`. Where `bbl` is not provided, it can be constructed: `borough_code + block.padStart(5,'0') + lot.padStart(4,'0')`.

BIN (Building Identification Number) is the secondary join key, useful for multi-building lots.

---

## 5. User Flows

### Flow 1: Site Evaluation (P0)

```
User arrives at map view
  -> Navigates to a neighborhood of interest (pan/zoom or search)
  -> Sees permit activity dots overlaid on the map
  -> Clicks a New Building permit marker
  -> Detail panel slides open with:
     - Permit details (already exists)
     - NEW: Zoning tab showing district, FAR, lot area, buildable SF
     - NEW: History tab showing all permits ever filed at this BBL
     - NEW: Violations tab showing open/closed violations
     - NEW: Sales tab showing ACRIS transaction history
     - NEW: Links to ZoLa, DOB BIS, ACRIS portal
  -> User assesses: "R8A zoning, 6.02 FAR, 10,000 SF lot, only 2.5 FAR
     built = 35,000 SF of unused development rights. No open violations.
     Last sale was $3.2M in 2019. This is worth pursuing."
  -> Clicks "Generate Report" to PDF the analysis
  -> Clicks "Set Alert" to monitor this BBL for future activity
```

### Flow 2: Market Scouting (P0/P1)

```
User enables the development heatmap layer
  -> Sees that East New York and Gowanus are glowing hot
  -> Zooms into Gowanus
  -> Toggles the rezoning layer -- sees the Gowanus rezoning boundary
  -> Filters to NB + DM permits only, last 90 days
  -> Sees 8 new building filings and 5 demolitions clustered
     along 3rd Avenue
  -> Clicks each to review: mostly 6-8 story mixed-use,
     filed by 3 different developers
  -> Toggles the sales layer -- sees 4 property sales in the
     last 6 months, prices trending up
  -> Conclusion: "This corridor is in early development cycle.
     Multiple developers are moving. I should acquire now
     before land prices reflect the activity."
```

### Flow 3: Competitive Intelligence (P1)

```
User searches for owner name: "Brookfield Properties"
  -> Map highlights all parcels associated with that owner
  -> Summary panel shows: 12 properties, $1.2B assessed value,
     3 active NB filings, 2 active demolition permits
  -> User clicks "Watch Owner" to receive alerts
  -> User reviews each active NB filing to understand
     Brookfield's pipeline: locations, sizes, projected completion
  -> Conclusion: "Brookfield is concentrating in Hudson Yards
     and Downtown Brooklyn. I should look elsewhere to avoid
     competing with them for tenants."
```

### Flow 4: Due Diligence Check (P1)

```
User receives a deal package for 450 West 33rd Street
  -> Searches the address in the platform
  -> Parcel panel loads automatically with all data
  -> Violations tab: 2 open DOB violations (facade, elevator)
  -> Complaints tab: 14 complaints in last 2 years (noise,
     construction debris)
  -> Environmental: No E-designation, not in a flood zone
  -> HPD: 3 open housing violations (residential portion)
  -> Sales: Last traded for $28M in 2021, mortgage of $20M
     recorded same day
  -> User exports the full site report as PDF
  -> Attaches to investment memo with note: "Open violations
     will need remediation, budget $150K. No environmental issues."
```

### Flow 5: Alert-Driven Workflow (P0/P1)

```
User has saved a view: "Williamsburg NB/DM, last 30 days"
  -> Alerts enabled: daily digest via email
  -> Tuesday 8am: receives email digest
     "3 new permits match your Williamsburg watch:
      - NB: 100 Kent Ave (12-story residential, est. $45M)
      - DM: 55 N 3rd St (3-story warehouse)
      - GC: 200 Bedford Ave (interior renovation, $2.1M)"
  -> Clicks the NB filing at 100 Kent Ave
  -> Platform opens directly to that permit with parcel view
  -> Reviews zoning, lot size, developer name
  -> Decision: "This is a direct competitor to my project at
     90 Kent Ave. I need to accelerate my timeline."
```

---

## 6. Technical Considerations

### Current Architecture (Preserved)

The existing architecture is well-suited for P0 features and should be preserved:

- **React + TypeScript + Vite**: Fast development iteration, strong type safety
- **OpenSeadragon**: Performant deep-zoom rendering for the isometric view (unique differentiator)
- **MapLibre GL**: Full-featured map view at /map with GeoJSON source/layer support
- **Tailwind CSS v4**: Rapid UI development
- **Client-side Socrata API calls**: No backend required for read-only public data
- **Vite proxy / Vercel rewrites**: Clean CORS handling without a server

### New Technical Requirements

**Parcel data fetching (P0):**
- BBL-keyed queries to MapPLUTO, DOB violations, DOB complaints, and ACRIS are simple Socrata `$where` filters. Each returns a small result set (typically <100 records per BBL). These can be fetched client-side on demand with no performance concerns.
- Use `Promise.all` to fetch all parcel datasets in parallel when the detail panel opens.
- Cache fetched parcel data in a client-side LRU cache (keyed by BBL, TTL 15 minutes) to avoid redundant API calls when users revisit parcels.

**Zoning overlay (P0):**
- MapPLUTO contains zoning district per lot but not boundary polygons. For the /map view, use DCP's zoning GeoJSON (available via BYTES of the BIG APPLE) served as a MapLibre vector source.
- For the isometric view, zoning can be displayed as text data in the detail panel (no polygon rendering needed on the pixel-art map).

**Heatmap layer (P0):**
- MapLibre GL JS natively supports heatmap layers via `type: 'heatmap'`. Use the existing GeoJSON permit source with a heatmap layer added alongside the circle layer.
- For the isometric view, render a canvas-based heatmap overlay positioned using the existing coordinate projection system.

**Alert system (P1):**
- Requires a backend service. Options:
  - Vercel Cron Functions (free tier supports daily cron) to poll Socrata APIs and compare against saved user filters
  - Vercel KV or Upstash Redis for storing user alert preferences and last-seen permit IDs
  - Resend or SendGrid for email delivery (both have generous free tiers)
- No user authentication required initially -- alerts can be keyed by email address with a magic-link confirmation flow.

**ACRIS integration (P1):**
- ACRIS data requires joining two datasets: Real Property Master (bnx9-e6tj) contains the BBL and document ID; Real Property Legals (8h5j-fqxa) contains document details. The join is on `document_id`.
- This join can be done client-side for single-parcel lookups (fetch both datasets filtered by BBL, join in JS).
- For bulk analysis (owner portfolio tracking), a backend cache or materialized view would be necessary.

**Performance budget:**
- Parcel detail panel: all data loaded within 2 seconds of click (parallel Socrata fetches)
- Map layers (zoning, flood, landmarks): rendered within 1 second of toggle (use vector tiles, not raw GeoJSON for large polygon datasets)
- Heatmap: re-rendered within 500ms of filter change
- Alert latency: new permits detected within 4 hours of appearing in NYC Open Data (daily Socrata poll with delta detection)

**Data freshness:**
- NYC Open Data / Socrata updates daily, typically overnight. DOB data lags 2-5 days from actual filing (this is noted in the current app and should be preserved).
- MapPLUTO is released annually by DCP. Stale data should be dated: "PLUTO v24.1 -- Last updated March 2024."
- ACRIS is updated daily for new recordings. Historical data is complete back to 1966 for Manhattan, 1985 for outer boroughs.

### Authentication and Authorization (P1)

For the free tier (current open-source version), no auth is needed. For pro features (alerts, saved views, exports), implement a lightweight auth layer:

- Magic link email authentication (no passwords to manage)
- Vercel KV or Supabase for user preferences storage
- Stripe for subscription billing ($500/month pro tier)
- Rate limiting: pro users get higher Socrata API throughput via an app token

### Mobile Considerations

The current app has responsive design with a collapsible sidebar. CRE developers primarily use this tool at their desk, but field site visits benefit from mobile access. The detail panel should be full-screen on mobile with a swipe-to-dismiss gesture.

---

## 7. Success Metrics

### North Star Metric

**Weekly Active Investigators (WAI):** Users who view the detail panel for 3+ distinct parcels in a week. This measures genuine site evaluation activity, not casual browsing.

### Leading Indicators

| Metric | Target (Month 3) | Target (Month 12) | How Measured |
|---|---|---|---|
| Weekly Active Investigators | 50 | 500 | Analytics: parcel detail panel opens per user per week |
| Parcel views per session | 4 | 6 | Average number of distinct BBLs viewed per session |
| Session duration | 8 min | 12 min | Time on site for sessions that include at least one parcel view |
| Alert subscriptions created | 20 | 300 | Count of saved views with alerts enabled |
| Alert open rate | 45% | 50% | Email digest open rate |
| CSV/PDF exports per week | 10 | 200 | Export button clicks |

### Lagging Indicators

| Metric | Target (Month 6) | Target (Month 12) | How Measured |
|---|---|---|---|
| Paid subscribers | 20 | 150 | Stripe subscription count |
| Monthly recurring revenue | $10,000 | $75,000 | Stripe MRR |
| Net Promoter Score | 40 | 50 | In-app survey (quarterly) |
| Churn rate (monthly) | <8% | <5% | Stripe cancellation rate |
| Organic referral rate | 15% | 25% | "How did you hear about us?" survey |

### Feature-Specific Metrics

| Feature | Success Metric | Target |
|---|---|---|
| Enriched Parcel View | % of sessions that open detail panel | 60% |
| Zoning Overlay | % of /map sessions with zoning layer enabled | 40% |
| Heatmap | % of /map sessions with heatmap enabled | 25% |
| Alerts | 30-day retention of alert subscribers | 70% |
| Owner Search | Searches per week | 100 |
| Export/Report | Exports per paying user per month | 4 |

### Qualitative Success Signals

- CRE developers say "I check this before ZoLa" or "this replaced three tabs I used to keep open"
- Users share site reports with colleagues, driving referral growth
- Users request custom alert criteria, indicating they rely on the alert workflow
- Real estate attorneys or consultants adopt the tool for due diligence, expanding beyond the developer persona

---

## 8. Competitive Landscape

### Direct Competitors

#### CoStar Group (CoStar, LoopNet)
- **What they do well:** Comprehensive commercial property database, lease comps, tenant data, sales comps, market analytics. Industry standard for institutional CRE.
- **What they miss:** Weak on NYC regulatory data. No real-time permit tracking. No zoning analysis (defers to third-party tools). No violation or complaint data. Data is proprietary and expensive ($500-2000+/month).
- **Our advantage:** Real-time permit intelligence, deep NYC regulatory integration (DOB, HPD, ACRIS, zoning), significantly lower price point. We own the "what is happening right now" layer they lack.

#### Reonomy
- **What they do well:** Property intelligence platform with ownership data, debt data, and property characteristics. Strong owner search and portfolio tracking.
- **What they miss:** No real-time permit data. Limited violation/complaint integration. Zoning data is basic (district name only, no FAR analysis). No alert system for new filings.
- **Our advantage:** Live permit feed, buildable analysis (unused FAR calculation), violation intelligence, alert system. We are the "activity layer" to their "static property layer."

#### Procore (Construction Intelligence)
- **What they do well:** Construction project management, bidding intelligence, early-stage project identification.
- **What they miss:** Focused on the construction phase, not site selection or acquisition. No zoning, sales, or regulatory data. No NYC-specific datasets.
- **Our advantage:** We serve the decision that happens before construction starts: "should I buy this site?"

#### ZoLa (NYC Dept of City Planning)
- **What they do well:** Authoritative zoning data, lot-level detail, city-operated and free. Excellent for single-parcel zoning lookup.
- **What they miss:** No permit data, no sales data, no violation data, no alerts, no portfolio tools. Single-parcel lookup only -- no map-wide visualization or comparison tools. Slow and clunky interface.
- **Our advantage:** We embed ZoLa's data into a real-time activity map. Instead of "look up one parcel on ZoLa," developers can "see all recent NB filings overlaid on zoning districts." We make zoning data spatial and contextual.

#### Marketproof (NYC Residential Focus)
- **What they do well:** NYC new development tracking for residential condos and rentals. Strong on pricing, absorption, and inventory data.
- **What they miss:** Residential-only. No commercial, office, industrial, or mixed-use coverage. No raw permit data or regulatory integration.
- **Our advantage:** All property types, all permit types, full regulatory stack.

### Indirect Competitors / Substitutes

| Tool | Role | Our Differentiation |
|---|---|---|
| DOB BIS website | Single-property permit/violation lookup | We aggregate across the entire city with filtering, alerts, and enrichment |
| ACRIS online portal | Single-property transaction search | We overlay transactions on a map with permit context |
| NYC Open Data portal | Raw dataset access | We join, visualize, and contextualize data that is otherwise tabular |
| Google Sheets + manual research | The "current tool" for many small developers | We eliminate 10+ hours/week of manual data assembly |
| Real estate attorneys | Due diligence research | We provide the first-pass screening that determines whether to engage an attorney |

### Competitive Positioning Matrix

```
                        Real-Time Permits    NYC Regulatory Depth
                        ----------------     --------------------
CoStar                  Low                  Low
Reonomy                 Low                  Medium
Procore                 Medium               Low
ZoLa                    None                 High (zoning only)
Marketproof             Medium               Medium (residential)
NYC Permit Pulse Pro    HIGH                 HIGH
```

### Defensibility

1. **Data integration moat.** Joining 12+ NYC datasets by BBL with correct normalization, deduplication, and presentation is non-trivial. Competitors would need significant NYC-specific engineering to replicate.

2. **Unique visual layer.** The isometric pixel-art map is a memorable, differentiated interface that no competitor can easily copy. It creates brand recognition and word-of-mouth ("have you seen the pixel art permit map?").

3. **Alert network effects.** As more users create alerts and saved views, we build an understanding of which areas and permit types are most valued. This informs product prioritization and data enrichment decisions.

4. **Community and open source.** The open-source base builds trust and attracts contributors. The pro layer monetizes value-added analysis while the free tier serves as a top-of-funnel acquisition channel.

---

## Appendix A: Phasing Summary

| Phase | Timeline | Features | Revenue Model |
|---|---|---|---|
| Phase 1 (P0) | Months 1-3 | Enriched Parcel View, Heatmap, Advanced Filters, Zoning Overlay, Basic Alerts | Free (growth) |
| Phase 2 (P1) | Months 4-8 | Sales Overlay, Violation Intel, Owner Tracking, CO Tracking, Rezoning Tracker | Pro tier: $500/mo |
| Phase 3 (P2) | Months 9-14 | Environmental Risk, Comps, Transit, Analytics Dashboard, PDF Reports | Enterprise tier: $1000/mo |

## Appendix B: Open Questions

1. **MapPLUTO data freshness.** PLUTO is released annually. Should we cache the latest release and serve it directly, or query Socrata on every request? Recommendation: cache with a version indicator.

2. **Socrata rate limits at scale.** Anonymous Socrata access is limited to ~1,000 requests/hour. With 100+ concurrent users each triggering 5-6 API calls per parcel view, we will hit limits. Mitigation: obtain an app token (40K/hour), implement server-side caching for frequently accessed BBLs, and consider bulk data downloads for static datasets (PLUTO, zoning).

3. **ACRIS data quality.** ACRIS transaction amounts are often $0 (tax-exempt transfers, LLCs, etc.). How should we handle these in the sales overlay? Recommendation: show them with a "nominal/undisclosed" label, but exclude from price trend calculations.

4. **Isometric view vs. Map view feature parity.** Some features (zoning polygons, heatmap, flood zones) are only feasible on the MapLibre /map view, not the isometric pixel-art view. Should both views be maintained equally, or should the /map view become the primary CRE tool? Recommendation: the /map view becomes the primary workspace for CRE users; the isometric view remains the memorable landing page and marketing differentiator.

5. **Pricing sensitivity.** Is $500/month the right price for small developers (Persona 3)? Consider a tiered model: $200/month for 1 borough + 3 alerts, $500/month for all boroughs + unlimited alerts + exports.

6. **Legal review.** Do we need a terms-of-service disclaimer about data accuracy? NYC Open Data is provided "as is" and we are not the authoritative source. Recommendation: yes, include a standard data disclaimer on every report and in the footer.
