# America's On-Site Data Center Power: 21,091 permitted units

*Wattlas data drop, 2026-12-09. Every figure comes from the Wattlas record set and is reproducible with `python3 tools/build_data_drops.py`.*

**Permit and filing documents list 21,091 on-site power units at 289 US data center campuses. Combined rating: 68.7 GW, of which 23.6 GW is prime behind-the-meter, 3.4 GW hybrid and 41.7 GW emergency backup.**

Nameplate is what the documents rate the engines and turbines at. Emergency generators run a fraction of the year, and permits cap their hours. The number measures the on-site power a site is allowed to have, not the energy it will burn. Prime and hybrid units are different: they are built to run.

## What we found

- **23.6 GW is prime behind-the-meter power, across 21 fleets.** Fermi America Project Matador (TX) alone lists 11.7 GW. Another 3.4 GW is hybrid and 41.7 GW is emergency backup (274 fleets).
- **Caterpillar engines account for 8,142 units, 59.0% of the 13,790 units whose maker is named.** Cummins follows with 2,120 and MTU with 1,703. 168 of 313 fleet records name a maker, 65% of all units.
- **VA 20.6 GW, TX 16.2 GW, GA 9.8 GW, PA 6.3 GW, UT 3.7 GW.** The top five states by combined rating, out of 25 states with a rated fleet.

## Role and rating

| Role | Fleets | Rating | Share of rating |
|---|---|---|---|
| Prime behind-the-meter | 21 | 23.6 GW | 34% |
| Hybrid | 18 | 3.4 GW | 5% |
| Emergency backup | 274 | 41.7 GW | 61% |
| **All roles** | **313** | **68.7 GW** | **100%** |

## Who made the units

Units with a named manufacturer. Share is of those 13,790 units. Fleets where the document gives only a count or rating carry no maker and are left out of this table.

| Manufacturer | Units | Share | Fleet records |
|---|---|---|---|
| Caterpillar | 8,142 | 59.0% | 127 |
| Cummins | 2,120 | 15.4% | 36 |
| MTU | 1,703 | 12.3% | 28 |
| Volvo Penta | 1,332 | 9.7% | 1 |
| Kohler | 254 | 1.8% | 11 |
| Rolls-Royce | 121 | 0.9% | 2 |
| Detroit Diesel | 52 | 0.4% | 4 |
| Solar Turbines | 33 | 0.2% | 2 |
| GE Vernova | 17 | 0.1% | 2 |
| ProEnergy | 8 | 0.1% | 1 |
| Generac | 6 | 0.0% | 1 |
| Baudouin | 2 | 0.0% | 1 |

## Largest prime behind-the-meter fleets

- **Fermi America Project Matador** (TX, construction): 11.7 GW prime behind-the-meter.
- **Homer City Energy Campus** (PA, construction): 4.4 GW prime behind-the-meter.
- **Project Kilby** (TX, site permit): 2.9 GW prime behind-the-meter.
- **Vantage OH2 Millersport Campus** (OH, site permit): 1.4 GW prime behind-the-meter.
- **EdgeConneX Ashville Data Center** (OH, site permit): 0.8 GW prime behind-the-meter.
- **Xai Colossus 3** (MS, operating): 0.6 GW prime behind-the-meter.

## The backup-generator document subset

For ozone and water screens we use a narrower set built from generator permit documents: 16,417 generators at 246 sites in 23 states, 45.0 GW of nameplate. It is a different build from the unit roll-up above, which adds prime and hybrid fleets and tags makers. 201 of the 246 source documents sit on a .gov or .us domain, and the rest are operator or press documents that state a generator count or rating.

- **16,417 generators, 45.0 GW nameplate, 246 sites.** 243 sites state a unit count, with a median of 42 units. 212 of the sites are pipeline campuses holding 41.4 GW of the nameplate.
- **Virginia holds the largest fleet:** 136 sites, 8,528 units, 19.7 GW.
- **139 sites (20.4 GW, 7,471 units) sit in EPA ozone nonattainment areas.** 27 of those are classified Serious or worse, with 5.2 GW.
- **19 sites (6.6 GW) sit in areas with extremely high baseline water stress (above 80% of supply withdrawn).** 5 sites are in both an ozone nonattainment area and an extremely water-stressed one, with 0.7 GW.

## By state

| State | Permitted sites | Generator units | Nameplate |
|---|---|---|---|
| VA | 136 | 8,528 | 19.7 GW |
| GA | 39 | 3,658 | 8.9 GW |
| UT | 14 | 1,004 | 3.7 GW |
| TX | 8 | 408 | 3.1 GW |
| DE | 1 | 516 | 1.7 GW |
| OR | 6 | 600 | 1.5 GW |
| PA | 4 | 72 | 1.3 GW |
| IL | 11 | 474 | 1.2 GW |
| MD | 2 | 271 | 0.8 GW |
| IN | 2 | 240 | 0.8 GW |

## EPA ozone status of the 139 nonattainment sites

| Classification | Sites |
|---|---|
| Moderate | 109 |
| Serious | 26 |
| Marginal | 3 |
| Extreme | 1 |

## Largest fleets

- **Fermi America Project Matador** (Amarillo, Carson County, TX). Unit count not on record, 2,000 MW nameplate. Ozone: attainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://fermiamerica.com/how-project-matador-stacks-up-against-competitors/>).
- **Project Washington (Starwood Digital Ventures)** (Delaware, New Castle County, DE). 516 units, 1,686 MW nameplate. Starwood Digital Ventures. Ozone: serious nonattainment. Baseline water stress: High (40-80%). Source document: [link](<https://documents.dnrec.delaware.gov/Admin/Public-Notices/CCE20250425/status-decision-application.pdf>).
- **Antelope Data Center** (Cedar City, Iron County, UT). 120 units, 1,500 MW nameplate. Pronghorn Development. Ozone: attainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://ironcountyut.gov/api/planning-commission/documents/2026-03-05-minutes.pdf>).
- **QTS Fayetteville Campus** (Fayetteville, Fayette County, GA). 572 units, 1,422 MW nameplate. QTS, Quality Technology Services. Ozone: attainment. Baseline water stress: Low - Medium (10-20%). Source document: [link](<https://epd.georgia.gov/document/document/30027-nar/download>).
- **Amazon Falls Township Campus (PNE100)** (Falls, Bucks County, PA). Unit count not on record, 891 MW nameplate. Amazon, Northpoint Development. Ozone: serious nonattainment. Baseline water stress: Medium - High (20-40%). Source document: [link](<https://files.dep.state.pa.us/RegionalResources/SERO/SEROPortalFiles/Community%20Info/AmazonDCFallsTwp/Final_Signed_AWS_Falls_Township_COA.pdf>).
- **CleanArc VA1** (Ruther Glen, Caroline County, VA). 1,332 units, 832 MW nameplate. Ozone: attainment. Baseline water stress: Medium - High (20-40%). Source document: [link](<https://www.deq.virginia.gov/home/showpublisheddocument/37147/639189502405330000>).
- **SDC Atla** (Winston, Douglas County, GA). 315 units, 788 MW nameplate. Ozone: attainment. Baseline water stress: Medium - High (20-40%). Source document: [link](<https://epd.georgia.gov/document/document/pa0426-1/download>).
- **Mci Data Center (SPAM-2005-0055)** (Ashburn, Loudoun County, VA). 221 units, 644 MW nameplate. Digital Realty. Ozone: moderate nonattainment. Baseline water stress: Low (<10%). Source document: [link](<https://www.deq.virginia.gov/home/showpublisheddocument/25839/638628759087230000>).
- **Cashvad Ventures LLC** (Manassas City, VA). 195 units, 615 MW nameplate. Cashvad Ventures. Ozone: moderate nonattainment. Baseline water stress: High (40-80%). Source document: [link](<https://www.deq.virginia.gov/home/showpublisheddocument/36250/639292149356970000>).
- **QTS Augusta Data Center Campus** (Augusta, Richmond County, GA). 236 units, 590 MW nameplate. QTS. Ozone: attainment. Baseline water stress: Medium - High (20-40%). Source document: [link](<https://epd.georgia.gov/document/document/sip-30169-nar/download>).

## Sites in both an ozone nonattainment area and extreme water stress

- **Compass Hoffman Estates** (Hoffman Estates, Cook County, IL). 205 units, 406 MW nameplate. Compass. Ozone: serious nonattainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://webapps.illinois.gov/EPA/WebSiteApi/api/PublicNotices/GetAirPermitDocument/9420>).
- **Gun Club Road Data Center - Phase 2** (Aurora, Arapahoe County, CO). 40 units, 108 MW nameplate. QTS. Ozone: serious nonattainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://oitco.hylandcloud.com/CDPHERMPublicAccess/api/Document/AQ2FhsPB5C%C3%81fwZhazL6YZeI3SYiA967kSKRWmI2fpqisrMVU054i5l5o3mOJlhS3hkednqN7USb%C3%899bDMpXAJ%C3%89bo%3D/>).
- **Amazon Data Services - DEN-22** (Aurora, Arapahoe County, CO). 26 units, 72 MW nameplate. Amazon. Ozone: serious nonattainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://oitco.hylandcloud.com/CDPHERMPublicAccess/api/Document/ATF6JS8Be9ROuEQfkF76lzGg9YJii5MvLHSuM2FnWaAg7VTrCj9PQZZuz0fhAZXnZoOq91g9DBkNT1018oZvS4s%3D/>).
- **CoreSite DE3 Data Center** (Denver County, CO). 14 units, 44 MW nameplate. Ozone: serious nonattainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://oitco.hylandcloud.com/CDPHERMPublicAccess/api/Document/AeaEg1P8OfoJpBvC8dXvaGugYfI7zQRnGBIoYN%C3%81ib59MwbGEfs012%C3%81DrCGtD5KwE%C3%81fhq29j10p45Ttt1q5dWMvs%3D/>).
- **Golden Valley Technology Hub** (Taft, Kern County, CA). 15 units, 38 MW nameplate. Beacon Data Centers, California Resources. Ozone: extreme nonattainment. Baseline water stress: Extremely High (>80%). Source document: [link](<https://files.ceqanet.lci.ca.gov/341651-1/attachment/f793rGD3fVYnkjXKQZ5M_ltLCRX3VoFOdvIth6eK0UjczExzBoHN3cewogrQ2J6II5H0DG960ig-KDVu0>).

## Method

- A fleet is a campus whose air permit, application, public notice or operator document gives a unit count or rating. Role is prime behind-the-meter, hybrid or emergency backup as the document describes the use. Maker and model come from the document where it names them.
- For the backup-generator subset, where several documents describe one campus we keep the one with the largest nameplate. 255 campus records resolve to 246 distinct fleets once a single permit document attached to several campus ids is counted once.
- Nameplate = units times rating as stated in or computed from the document. Documents include approved permits, applications and operator statements, so a site may not have installed every unit.
- Ozone status uses the EPA designation for the site's location. Water stress uses the baseline score at the site.
- Organisations only. No individuals are named.

**Credits.** Water stress: WRI Aqueduct 4.0, licensed CC BY 4.0.
