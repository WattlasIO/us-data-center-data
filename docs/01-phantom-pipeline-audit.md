# The Phantom Pipeline Audit: press release vs. permit and dirt

*Wattlas data drop, 2026-12-09. Every figure comes from the Wattlas record set and is reproducible with `python3 tools/build_data_drops.py`.*

**1,325 US data center campuses have a public record or an operator statement behind their stage. A further 2,251 sit in our catalog as tracker-only rows that no filing supports, and we keep them out of the pipeline count.**

## What we found

- **1,325 confirmed campuses in 46 states.** Of 1,487 campuses that clear our lead stage, 1,325 carry a stage proven by a dated public record (1,190) or a first-party company statement (135). 35 are held out because they are flagged withdrawn or denied, and 127 because we cannot yet cite a stage record.
- **551 of them (42%) have not reached a site permit:** 358 announced and 193 in zoning. 774 hold a site permit, a building permit or are under construction.
- **661 tracker-only rows carry a pipeline stage word with no filing behind it** (507 "announced", 140 "site permit", 13 zoning, 1 construction). 117 of them state a capacity, adding up to 52.9 GW. That figure is not in any total below.
- **The ground agrees with the paper more often than not.** Our satellite check scored 963 confirmed campuses against a 2022 baseline: 456 (47%) show land cleared or a new pad. 48% of campuses still labelled "announced" already show clearing, and 62% of those labelled "construction" do. Only 5 construction-stage campuses show unbroken vegetation at the mapped point.

## Confirmed pipeline by permit stage

Capacity is split by provenance. **Grounded** means the figure appears in a primary record or operator statement. **Reported** means a secondary source gives the figure. **Estimated** is a range with its formula on the record page, shown with ≈. Campuses with none of these read "not on public record yet" and count as zero in every sum.

| Stage | Campuses | Grounded MW | Reported MW | Estimated range | MW not on record (campuses) |
|---|---|---|---|---|---|
| Announced | 358 | 43.5 GW | 48.9 GW | ≈13.6–72.5 GW | 88 |
| Zoning filed | 97 | 10.8 GW | 31.2 GW | ≈4.4–22.0 GW | 18 |
| Zoning approved | 96 | 10.3 GW | 29.6 GW | ≈5.1–26.3 GW | 8 |
| Site permit | 579 | 32.2 GW | 51.8 GW | ≈16.4–68.6 GW | 130 |
| Building permit | 65 | 0.3 GW | 4.2 GW | ≈1.5–5.1 GW | 20 |
| Construction | 130 | 41.5 GW | 34.4 GW | ≈2.1–8.7 GW | 10 |
| **All stages** | **1,325** | **138.5 GW** | **200.1 GW** | **≈43.0–203.2 GW** | **274** |

Across all stages the confirmed set states 338.6 GW of capacity, 138.5 GW of it grounded. 598 campuses carry a stated figure, 453 carry an estimate only and 274 carry neither.

## Paper vs. dirt: the satellite check

For each confirmed campus with a located point we compared 10 m satellite imagery from a 2022 baseline with the latest clear scene, in a window of about 28.6 acres around the mapped point. "Cleared or new pad" combines land cleared since baseline and a new pad or shell expansion. "Existing footprint" is ground that was already industrial at baseline. Imagery at this resolution is an estimate and a prompt to look closer. It does not replace a permit.

| Stage | Scored | Cleared or new pad | Share | Existing footprint | Unbroken vegetation |
|---|---|---|---|---|---|
| Announced | 168 | 80 | 48% | 57 | 11 |
| Zoning filed | 53 | 27 | 51% | 8 | 7 |
| Zoning approved | 64 | 37 | 58% | 11 | 8 |
| Site permit | 516 | 221 | 43% | 192 | 11 |
| Building permit | 57 | 26 | 46% | 25 | 1 |
| Construction | 105 | 65 | 62% | 26 | 5 |
| **All stages** | **963** | **456** | **47%** | **319** | **43** |

An aerial read of 973 confirmed campuses from 0.3–1.0 m aerial frames (from 34,933 frames across 5,800 campuses) finds structures or active grading at 403 and open greenfield at 516. 61 of 105 construction-stage campuses show structures or grading.

## Phantom megawatts: capacity on paper vs. the physical record

We checked 535 campuses that have both a stated or announced capacity and at least one physical signal on record against what that record can carry: permitted generator nameplate, parcel acreage and building footprint, each converted with a calibrated 75th-percentile MW-per-unit rate. **23 campuses state at least 3x more capacity than that ceiling.** Together they put 17.7 GW on paper against a physical ceiling of 2.6 GW.

**Project Spade Campus, Montgomery County, MO: 1,200 MW stated against a Missouri DNR construction permit application for backup generators: 11 at 3000 kW (33 MW nameplate), a 48.9x divergence from the calibrated ceiling of 25 MW.** [Read the filing](<https://dnr.mo.gov/sites/dnr/files/vfc/2026/09/main/project-spade-data-center-new-florence-construction-application-submitted-july-2026-new.pdf>).

Read a divergence as "most of the stated MW has no permitted or physical footprint on record yet", not as false. A generator permit often covers phase 1 only, and owner-supplied power and later phases can also explain a gap. 6 of the 23 are 10x or more, the median is 5.5x, and 18 link to the public document behind the physical figure.

| Campus | Place | Stage | MW on the record (basis) | Physical ceiling MW | Divergence | Physical signal | Record |
|---|---|---|---|---|---|---|---|
| **Project Spade Campus** | Montgomery County, MO | Announced | 1,200 (stated) | 25 | **48.9x** | permitted backup generators: backup generators: 11 at 3000 kW | [filing](<https://dnr.mo.gov/sites/dnr/files/vfc/2026/09/main/project-spade-data-center-new-florence-construction-application-submitted-july-2026-new.pdf>) |
| **Joule Energy and Data Center Campus** | Millard County, UT | Site permit | 4,000 (announced) | 130 | **30.8x** | permitted backup generators: backup generators: 69 at 2531 kW | [filing](<https://daqpermitting.utah.gov/DocViewer?IntDocID=160548&contentType=application%2Fpdf>) |
| **Google Kansas City Data Center (Hunt Midwest Business Center)** | Clay County, MO | Listed | 700 (announced) | 27 | **26.3x** | building footprint at the site pin: 24,972 sq ft building footprint at the site pin | no link (footprint at site pin) |
| **Blockfusion Niagara Falls** | Niagara County, NY | Announced | 300 (stated) | 20 | **15.2x** | building footprint (sq ft): 39,370 sq ft building footprint (11 buildings, PNNL IM3) | [filing](<https://doi.org/10.57931/17054299>) |
| **QTS Glendale** | Maricopa County, AZ | Construction | 750 (stated) | 57 | **13.1x** | parcel acreage: 16.34 acres (parcel) | [filing](<https://gis.maricopa.gov/arcgis/rest/services/IndividualService/Parcel/MapServer/1>) |
| **T5@ATL III** | Douglas County, GA | Site permit | 300 (announced) | 24 | **12.4x** | permitted backup generators: backup generators: 10 x 3,250 kW MTU 20V4000 DS3250 diesel emergency generators (32.5 MW total), GA EPD ON-27709 (2021-02-01) | [filing](<https://air.gaepd.org/Permits/View/ON-27709>) |
| **Core Scientific Hunt County / Quinlan Campus (GVT-1 / Telios)** | Hunt County, TX | Site permit | 285 (stated) | 37 | **7.8x** | parcel acreage: 10.46 acres (parcel) | [filing](<https://feature.geographic.texas.gov/arcgis/rest/services/Parcels/stratmap_land_parcels_48_most_recent/MapServer/0>) |
| **Hansen Farm Data Center** | Prince William County, VA | Construction | 910 (announced) | 120 | **7.8x** | parcel acreage: pwc_dc_campus REZ1990-0076:68 | [filing](<https://gisweb.pwcva.gov/arcgis/rest/services/Planning/Build_Out_Analysis/MapServer/10/query?where=OBJECTID%3D68&outFields=*&f=html>) |
| **HYPER - CHILDRESS** | Childress County, TX | Site permit | 1,000 (stated) | 150 | **6.8x** | parcel acreage: 42.0 acres (parcel) | [filing](<https://feature.geographic.texas.gov/arcgis/rest/services/Parcels/stratmap_land_parcels_48_most_recent/MapServer/0>) |
| **Gemini Data Center Sioux Falls** | Minnehaha County, SD | Announced | 500 (announced) | 79 | **6.4x** | building footprint at the site pin: 73,700 sq ft building footprint at the site pin | no link (footprint at site pin) |
| **ARGO DATA CENTER** | Dickens County, TX | Site permit | 800 (stated) | 140 | **5.9x** | building footprint at the site pin: 128,241 sq ft building footprint at the site pin | no link (footprint at site pin) |
| **WILDWOOD DATA CENTER** | Jasper County, MO | Site permit | 200 (stated) | 36 | **5.5x** | parcel acreage: 10.3 acres (parcel) | [filing](<https://www.joplingis.org/hosting/rest/services/Hosted/JascoParcels52626_view/FeatureServer/0>) |
| **Google Pine Island Campus** | Goodhue County, MN | Site permit | 780 (stated) | 150 | **5.2x** | building footprint (sq ft): 300,000 sq ft | [filing](<https://pineislandmn.gov/skyway>) |
| **LINCOLN DATA CENTER** | Cumberland County, NJ | Construction | 300 (stated) | 58 | **5.2x** | building footprint (sq ft): 115,607 sq ft building footprint (1 building, PNNL IM3) | [filing](<https://doi.org/10.57931/17054299>) |
| **Stargate Milam County (Orion)** | Milam County, TX | Construction | 1,200 (stated) | 270 | **4.4x** | building footprint (sq ft): 548,950 sq ft | [filing](<https://www.tdlr.texas.gov/TABS/Search/Project/TABS2026017746>) |
| **Sterling Data Center (Menlo Digital)** | Loudoun County, VA | Announced | 144 (announced) | 34 | **4.3x** | building footprint at the site pin: 31,700 sq ft building footprint at the site pin | no link (footprint at site pin) |
| **Remington Site Data Center** | Herkimer County, NY | Announced | 400 (requested) | 100 | **4.0x** | building footprint at the site pin: 94,389 sq ft building footprint at the site pin | no link (footprint at site pin) |
| **CMH01 HOLDINGS LP** | Clark County, OH | Site permit | 150 (stated) | 40 | **3.8x** | building footprint (sq ft): 79,937 sq ft building footprint (1 building, PNNL IM3) | [filing](<https://doi.org/10.57931/17054299>) |
| **GigaPop Red Oak** | Ellis County, TX | Zoning approved | 540 (announced) | 140 | **3.7x** | building footprint (sq ft): 288,830 sq ft building footprint (1 building, PNNL IM3) | [filing](<https://doi.org/10.57931/17054299>) |
| **NTT Ashburn Campus (Ashburn Technology Park / VA1-VA9)** | Loudoun County, VA | Construction | 224 (stated) | 65 | **3.5x** | parcel acreage: 18.43 acres (parcel) | [filing](<https://services1.arcgis.com/MxjRokvPm7bjslyR/arcgis/rest/services/Stacked_Parcels_Owner/FeatureServer/0/query>) |
| **Hanover Technology Park** | VA | Zoning approved | 2,400 (stated) | 700 | **3.4x** | parcel acreage: 200 acres | [filing](<https://communitydevelopment.hanovercounty.gov/etrakit/viewAttachment.aspx?Group=PROJECT&ActivityNo=REZ2022-00008&key=PCDC%3A241022104845798>) |
| **11751 Meadowville Owner LLC c/o GFH Capital Ltd** | Chesterfield County, VA | Site permit | 300 (stated) | 99 | **3.0x** | parcel acreage: 28.14 acres (parcel) | [filing](<https://services3.arcgis.com/TsynfzBSE6sXfoLq/arcgis/rest/services/Cadastral/FeatureServer/3/query>) |
| **CARBON NODE EAST DEVELOPMENT LLC computer data center equipment exemption (owner)** | Carbon County, PA | Announced | 350 (stated) | 120 | **3.0x** | parcel acreage: 33.01 acres (parcel) | [filing](<https://gis.carboncounty.com/arcgis/rest/services/Parcels_Universal/MapServer/0>) |

## Where the confirmed pipeline sits

| State | Confirmed campuses | Stated MW |
|---|---|---|
| VA | 322 | 31.1 GW |
| TX | 206 | 77.3 GW |
| GA | 94 | 23.4 GW |
| PA | 75 | 36.6 GW |
| IL | 71 | 5.4 GW |
| MN | 67 | 4.6 GW |
| OH | 67 | 23.4 GW |
| AZ | 49 | 6.3 GW |
| IN | 30 | 7.2 GW |
| CO | 27 | 0.5 GW |

## Receipts

Each line names the campus, the stage we hold, the capacity with its provenance, and the public record that proves the stage.

- **Carbon Node East Development LLC** (Nesquehoning, Carbon County, PA). Announced since 2026-02-25; 350 MW (stated in a primary record). Named party: Carbon Node East Development, Keel Infrastructure. 10 m satellite imagery shows land cleared since 2022 (latest scene 2026-11-20). Record: [public record, 2026-02-25](<https://gis.dep.pa.gov/DataCenterPermitTracker>).
- **Blockfusion Niagara Falls** (Niagara Falls, Niagara County, NY). Announced since 2024-04-10; 300 MW (stated in a primary record). 10 m satellite imagery shows a new pad or shell since 2022 (latest scene 2026-11-21). Record: [public record, 2024-04-10](<https://dec.ny.gov/news/environmental-notice-bulletin/2024-04-10/seqr/city-of-niagara-falls-north-east-data-llc-data-center-blockfusion>).
- **Pennsylvania Digital 1 (PAX-1)** (Carlisle, Cumberland County, PA). Construction since 2026-08-18; 1,350 MW (stated in a primary record). Named party: Carlisle Development Partners, Pennsylvania Data Center Partners. 10 m satellite imagery shows land cleared since 2022 (latest scene 2026-11-20). Record: [public record, 2026-08-18](<https://middlesextwp.com/wp-content/uploads/2026/08/Community-Benefits-Agreement-8-18-26-Clean1849213.414.pdf>).
- **Meta El Paso Data Center** (El Paso County, TX). Construction since 2023-12; 1,000 MW (stated in a primary record). Named party: Meta. 10 m satellite imagery shows a new pad or shell since 2022 (latest scene 2026-11-23). Record: [public record, 2023-12](<https://www.elpasotexas.gov/data-centers>).
- **PORTS-Pike Technology Campus** (Piketon, Pike County, OH). Site permit since 2026-09-29; 10,000 MW (stated in a primary record). Named party: SB Energy. Record: [public record, 2026-09-29](<https://dam.assets.ohio.gov/image/upload/epa.ohio.gov/Public/DSW/Construction.pdf>).
- **GW Ranch** (Fort Stockton, Pecos County, TX). Site permit since 2025-08-04; 7,650 MW (stated in a primary record). Named party: Pacifico Energy Group. Record: [public record, 2025-08-04](<https://data.texas.gov/resource/9iad-hrn8.json?ref_num_txt=RN112259775>).
- **Hanover Technology Park** (Ashland, VA). Zoning approved since 2024-03-27; 2,400 MW (stated in a primary record). Named party: Tract. Record: [public record, 2024-03-27](<https://www.hanovercounty.gov/CivicAlerts.aspx?AID=770>).
- **Tract Sapphire** (Lyon County, NV). Zoning approved since 2025-09-17; 1,600 MW (stated in a primary record). Named party: Tract. Record: [company statement, 2025-09-17](<https://www.tract.com/news/tract-expands-its-greater-reno-portfolio-closing-on-1060-acres-in-silver-springs-nevada-following-successful-rezoning-and-development-agreement-with-lyon-county/>).

## Method

- Confirmed = in the Wattlas product (US state or DC, past the lead stage, flagged neither "no data center", "withdrawn" nor "denied") and the stage is proven by a public record or a first-party company statement. Third-party tracker rows never prove a stage.
- Unconfirmed = tracker-only catalog rows (2,251 in the published coverage count). The 661 figure counts leads in the full graph that carry a pipeline stage word.
- Satellite and aerial reads are estimated signals. Capacity sums skip campuses with no capacity on the record.
- Divergence = stated or announced MW divided by the largest physical ceiling available for the campus (generator nameplate, parcel acres or building footprint, each times a calibrated 75th-percentile MW per unit, taking the largest). Flag threshold 3x. Footprint-at-pin rows have no public document link.
- Organisations only. No individual landowners or personal contacts appear.
