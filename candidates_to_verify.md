# Candidates to Verify Manually

48 candidates that didn't auto-verify (12 WEAK + 36 FAIL). Sorted by fit for Paul's profile: Director/VP commercial/BD/partnerships at mission-driven data companies, strong preference for ocean/maritime/climate with non-profit tolerance. Defense/intel hard-excluded.

**How to use this file:**
1. Work top to bottom — high priority first.
2. For each entry, find the real careers URL (click through from the main site, check their LinkedIn "About" page, or Google "{Company} careers").
3. Once you have a verified URL, add it:
   ```
   python3 add_company.py "Company Name" "https://verified.careers.url"
   ```
4. Cross off entries in this file as you go (just delete the line or add `~~strikethrough~~`).

---

## TIER 1 — High Priority (ocean/climate/CDR, strongest fit)

These are most worth your time. If only 10 get verified, pick these.

| Company | Candidate URL | Why it fits | Status |
|---|---|---|---|
| **Vesta** | https://www.vesta.earth/careers | Ocean CDR — literally the intersection of your ocean background + commercial CDR growth | FAIL 404 |
| **Running Tide** | https://www.runningtide.com/careers | Ocean carbon removal, partnerships with Microsoft. Fits GFW-alum profile perfectly | FAIL conn |
| **Ebb Carbon** | https://www.ebbcarbon.com/careers | Ocean alkalinity enhancement — commercial CDR | FAIL 404 |
| **Seabound** | https://www.seabound.co/careers | Ship-based carbon capture — maritime + CDR | FAIL 404 |
| **Nautilus Labs** | https://nautiluslabs.com/careers/ | Maritime AI, fleet optimization | FAIL conn |
| **Shone** | https://www.shone.ai/careers | Autonomous shipping | FAIL no keywords |
| **IUCN** | https://www.iucn.org/about-iucn/jobs | Largest env NGO, oceans program matches GFW work | WEAK (JS-rendered) |
| **Fleetzero** | https://fleetzero.com/careers | Electric container shipping | FAIL 404 |
| **Salient Predictions** | https://salientpredictions.com/careers/ | Maritime/weather subseasonal forecasting | FAIL 404 |
| **AER Atmospheric Research** | https://www.aer.com/careers/ | Maritime/climate analytics, commercial | FAIL no keywords |

## TIER 2 — High Priority (CDR / climate VC portfolios / climate NGOs)

| Company | Candidate URL | Why it fits | Status |
|---|---|---|---|
| **Holocene** | https://www.holocene.company/careers | Amine-based DAC | FAIL conn |
| **Spiritus** | https://spiritus.earth/careers | Direct air capture, ex-Los Alamos | FAIL conn |
| **Verdox** | https://verdox.com/careers/ | Electrochemical CDR | FAIL 404 |
| **Noya** | https://www.noya.co/careers | DAC using existing cooling towers | FAIL 404 |
| **Elemental Excelerator Portfolio** | https://jobs.elementalexcelerator.com/jobs | Climate accelerator — portfolio boards produce high volume | FAIL 404 |
| **MCJ Collective Portfolio** | https://jobs.mcjcollective.com/jobs | My Climate Journey — ~600 portfolio companies | FAIL conn |
| **Voyager Ventures Portfolio** | https://jobs.voyagervc.com/jobs | Climate VC Getro board | FAIL conn |
| **World Fund Portfolio** | https://jobs.worldfund.vc/jobs | European climate VC | FAIL conn |
| **Systemiq Capital Portfolio** | https://jobs.systemiq.earth/jobs | Climate investment firm | FAIL conn |
| **SOSV Portfolio** | https://jobs.sosv.com/jobs | HAX/IndieBio — hard tech accelerator | FAIL conn |
| **At One Ventures Portfolio** | https://jobs.atoneventures.com/jobs | Climate VC | WEAK (JS-rendered) |
| **Moore Foundation** | https://www.moore.org/careers | Gordon & Betty Moore — marine conservation funding | WEAK (JS-rendered) |
| **MacArthur Foundation** | https://www.macfound.org/about/careers | Climate solutions grants | WEAK (JS-rendered) |
| **Stockholm Environment Institute** | https://www.sei.org/about-sei/vacancies/ | Climate policy/data research | FAIL 403 |
| **UNEP** | https://www.unep.org/jobs | UN Environment Programme | FAIL 403 |
| **Coral Reef Alliance** | https://coral.org/careers/ | Marine conservation | FAIL 404 |

## TIER 3 — Medium Priority (geospatial SaaS, agtech, weather)

Your core expertise but less mission-driven.

| Company | Candidate URL | Why it fits | Status |
|---|---|---|---|
| **Placer.ai** | https://www.placer.ai/careers | Location intelligence — your domain | FAIL 404 |
| **Ceres Imaging** | https://www.ceresimaging.net/careers/ | Aerial imagery for ag | FAIL 404 |
| **Understory** | https://understoryweather.com/careers/ | Hyperlocal weather/insurance | FAIL 404 |
| **Carbon Robotics** | https://carbonrobotics.com/careers | AI-powered farm equipment | WEAK (JS-rendered) |
| **Indigo Ag** | https://www.indigoag.com/careers | Soil carbon + ag data | WEAK (JS-rendered) |
| **BeeHero** | https://beehero.io/careers/ | Pollination data (Israeli agtech) | WEAK (JS-rendered) |
| **Kilimo** | https://kilimo.com/careers/ | LATAM precision ag | FAIL 404 |
| **Greeneye Technology** | https://www.greeneye.technology/careers/ | AI precision spraying | FAIL conn |
| **NatureServe** | https://www.natureserve.org/careers | Biodiversity data | WEAK (JS-rendered) |

## TIER 4 — Lower Priority (emissions, ocean adjacent)

| Company | Candidate URL | Why it fits | Status |
|---|---|---|---|
| **Kairos Aerospace** | https://kairosaerospace.com/careers/ | Methane detection from planes | FAIL 403 |
| **Bridger Photonics** | https://www.bridgerphotonics.com/careers | Methane detection lidar | WEAK (JS-rendered) |
| **LongPath Technologies** | https://www.longpathtech.com/careers | Methane monitoring | FAIL 404 |
| **Project Canary** | https://www.projectcanary.com/careers/ | Emissions certification | WEAK (JS-rendered) |
| **Amogy** | https://amogy.co/careers/ | Ammonia-powered shipping | WEAK (JS-rendered) |
| **ZeroNorth** | https://zeronorth.com/careers/ | Shipping emissions/optimization | WEAK (JS-rendered) |
| **Aquabyte** | https://aquabyte.ai/careers/ | Aquaculture computer vision | FAIL 404 |

## TIER 5 — Skip (defense/federal hard-exclusion or misaligned)

Your profile hard-excludes defense/intel. NOAA/USGS are government — slow hiring cycles and civil-service pay bands unlikely to fit a Director role at your level.

| Company | Reason to skip |
|---|---|
| Leidos | Defense contractor — hard exclusion |
| SAIC | Defense contractor — hard exclusion |
| NOAA | Government civil service |
| USGS | Government civil service |

---

## WEAK Entries — These pages exist but may need `playwright` type

The URL below returns 200 with "jobs"/"careers" keywords, but the requests-based scrape couldn't find any job-posting links (usually because the page is JavaScript-rendered). If you want to include these, add them with `playwright` type:

```
python3 add_company.py "Amogy" "https://amogy.co/careers/" playwright
```

Candidates that may work with playwright: At One Ventures Portfolio, BeeHero, Bridger Photonics, Carbon Robotics, IUCN, Indigo Ag, MacArthur Foundation, Moore Foundation, NatureServe, Project Canary, ZeroNorth.

Note: expect most of these to fail even with Playwright — JS-rendered pages often need custom handling. Only worth enabling if you really want that company tracked.

## Parked from Payload intel (ATS probes missed; verify manually)

| Company | Candidate URL | Why it fits | Status |
|---|---|---|---|
| **ORBES** | https://orbes.space/careers | Outreach radar 71.5; pre-seed inspection sats; apply.workable.com/orbes account exists but unconfirmed as theirs, zero jobs | parked 2026-09-07, radar backlog audit |
| ~~Gilat Satellite Networks~~ | https://www.gilat.com/career/ | Radar 34.0; careers behind Sucuri JS challenge, old Comeet board dead; needs a real browser | VERIFIED 2026-09-09, added to companies.yaml (Comeet board 39.005, 37 jobs incl. two Director BD roles) |
| **Seagate Space** | https://seagatespace.com/ | Radar 79.0; 2025 offshore-launch startup, site has NO careers page, LinkedIn-only hiring | parked 2026-09-07, radar backlog audit |
| **Sophia Space** | https://sophia.space/ | Radar 69.5; no careers page, jobs via LinkedIn/ZipRecruiter only | parked 2026-09-07, radar backlog audit |
| **Starfighters Space** | https://starfightersspace.com/ | Radar 51.5; no careers section on site, no ATS found | parked 2026-09-07, radar backlog audit |
| **NordSpace** | https://www.nordspace.ca/careers | Radar 56.5; careers page is an unfinished Webflow template, real path careers@nordspace.com | parked 2026-09-07, radar backlog audit |
| **Mission Space** | https://www.mission.space/ | Radar 56.0; space-weather co, no careers page at all, LinkedIn-only | parked 2026-09-07, radar backlog audit |
| ~~Simera Sense~~ | https://simerasense.com/ | Payload 2026-09-08: hyperspectral EO payload for Galaxia; South African optical payload maker, commercial-stage EO hardware; site unreachable from probe, no ATS found | VERIFIED 2026-09-09, added to companies.yaml (simera-sense.breezy.hr, 5 open roles) |
| ~~Galaxia~~ | https://www.galaxia.ca/ | Payload 2026-09-08: Canadian EO constellation buying a hyperspectral payload from Simera Sense; site unreachable from probe, no ATS found | VERIFIED 2026-09-09, added to companies.yaml (gx.space/careers, 15 listings incl. 3 regional BD Manager roles) |
| ~~Orbital Lasers~~ | https://www.orbitallasers.jp/ | Payload 2026-09-08: Japanese laser debris-removal and spaceborne optics company, equity investment in LogistLab; site unreachable from probe, no ATS found | VERIFIED 2026-09-09, added to companies.yaml (hrmos.co board, 32 open roles) |
| **Aegis Aerospace** | https://aegisaero.com/careers | Payload 2026-09-08: DoD task order for defense payload development; hosted-payload integrator; careers page returns 406 to probes, no ATS found | parked 2026-09-08, daily newsletter harvest |
| ~~Maritime Launch Services~~ | https://www.maritimelaunch.com/careers | Payload 2026-09-08: Spaceport Nova Scotia agreement with Isar Aerospace; careers page is plain HTML with no ATS links | VERIFIED 2026-09-09, added to companies.yaml (maritimelaunch.com/careers, 6 listings incl. COO and CFO) |
| **Project-S** | https://www.project-s.space/careers | Payload 2026-09-08: German SSA startup out of stealth with multimillion-euro backing, in-orbit demo next month; careers page has no ATS links yet | parked 2026-09-08, daily newsletter harvest |
| ~~Starlab Space~~ | https://apply.workable.com/starlab/ | Outreach radar; Workable account named Starlab exists but lists zero jobs, unconfirmed as theirs | RESOLVED 2026-09-09, no separate board: Starlab hires through the Voyager Technologies Greenhouse board already in companies.yaml |
| **GD1** | https://gd1.vc/ | Outreach radar; New Zealand venture fund, not an operating company, no careers board expected | parked 2026-09-08, radar cross-check |
| **SaxaVord Spaceport** | https://saxavord.com/recruitment/ | Payload 2026-09-09: receiving 30M GBP from the UK government plus 30M GBP private; UK vertical launch spaceport on Unst, Shetland. Recruitment page loads but states no positions currently available, and past postings sit at top level slugs with no stable substring | parked 2026-09-09, daily newsletter harvest |
| **LogistLab** | https://logistlab.biz/recruit/ | Payload 2026-09-08: named in an Orbital Lasers equity investment for spaceborne telescopes and optics. The only company of this name is a Kyoto optics R and D venture (precision mirrors, Seimei telescope heritage); its recruit page links four role titles to one generic page, so there is no per job URL. Re-read the Payload item before adding, the name may refer to a firm with no web presence yet | parked 2026-09-09, daily newsletter harvest |
| **Skynopy** | https://www.welcometothejungle.com/en/companies/skynopy/jobs | Payload 2026-09-10: launched Global AKAR with Eutelsat, a software-defined ground network; ground-station-as-a-service for LEO operators, 15+ stations, EUR 15M raised | parked 2026-09-10, daily newsletter harvest |
| **Charter Space** | https://www.charter.space/careers | Payload 2026-09-10 (paid sponsor slot, not editorial): US space insurance brokerage; careers page returns 200 but lists zero roles | parked 2026-09-10, daily newsletter harvest |
| **Venturi Space** | none found | Payload 2026-09-10: unveiled the ALTA LUNA lunar utility vehicle; neither venturi-space.com nor venturispace.com resolved from probe | parked 2026-09-10, daily newsletter harvest |
| **UNIVITY** | none found | Payload 2026-09-10: claims first mmWave 5G NTN connection with shared uplink and downlink spectrum; real domain unidentified, univity.space is parked for sale | parked 2026-09-10, daily newsletter harvest |
| **Vaya Defense and Space** | none found | Payload 2026-09-10: hybrid propulsion, signed an MoU with Starfighters Space for suborbital air-launch; no board located | parked 2026-09-10, daily newsletter harvest |
| **Interstellar Mapping** | none found | Payload 2026-09-10: co-founder in the Off World panel lineup; commercial status unconfirmed, weakest candidate in this batch | parked 2026-09-10, daily newsletter harvest |
| **Thales Alenia Space** | none found | Payload 2026-09-22: signed an MoU with Dhruva Space on LEO constellations and ground infrastructure; European space prime. thalesaleniaspace.com/en/careers returns 404 and no ATS slug resolved | parked 2026-09-22, daily newsletter harvest |
| **ORBITInsure** | none found | Payload 2026-09-22: joined the Commercial Space Federation; space insurance, a risk and data pricing vertical adjacent to the AXA and British Marine deals. orbitinsure.com did not resolve at all, likely no public site under that spelling | parked 2026-09-22, daily newsletter harvest |

Re-check notes, 2026-09-09 radar cross-check (all still parked, same outcome as 2026-09-07):
- **ORBES** is not European and not Earth observation: it is a Los Angeles Techstars company building in-space inspection and maintenance robots. orbes.space/careers is a real page with one open role, but applications go to an email address and there are zero per job links.
- **Seagate Space** has nothing to do with Seagate Technology or data storage. It is a 2025 St. Petersburg FL startup building modular offshore sea launch platforms, with a Firefly co-design agreement. Site has no careers page at all.
- **NordSpace** is an environment failure rather than a company failure: nordspace.ca serves a TLS stack this machine cannot negotiate, so the board could not be read. Worth one retry from a machine with modern OpenSSL. Do not use nordspace.com, it is a stale Webflow template.
- **Sophia Space**, **Mission Space** and **Starfighters Space** have no careers page on their own sites, confirmed against each site's sitemap. LinkedIn is the only route.
- **GD1** is confirmed a New Zealand venture fund, not an operating company. Its portfolio aggregator at careers.gd1.vc/jobs is live but would pollute companies.yaml with unrelated roles.
- **GHGSat** is NOT missing from companies.yaml; it is already tracked under the name "GHG Sat" (workable_api). The outreach radar spells it without the space.

Re-check notes, 2026-09-10 radar cross-check (no growth; every hit was an alias or spelling artifact, or already parked):
- The cross-check flagged 18 proactive_targets as missing from companies.yaml. Five were subsidiary naming of tracked parents (ICEYE US, EnduroSat USA, Kepler Communications US, Anduril Maritime, EarthDaily Analytics) and three were tracked under different strings (Apex is "Apex Space", Umbra is "Umbra Space (Umbra Lab)", ULA is "United Launch Alliance").
- The remaining nine were the known backlog. GHGSat is tracked as "GHG Sat"; Starlab Space resolves to the Voyager Technologies board; GD1 is a venture fund; Seagate Space, Sophia Space, Mission Space, Starfighters Space and NordSpace stay parked with the same outcomes as 2026-09-07.
- ORBES row URL corrected to orbes.space/careers (www.orbes.us was the wrong domain). orbes.space/careers is a real Framer page with one open role, but applications go to a mailto and there are no per job URLs, so it stays parked rather than becoming html_links. It would fit the manual_check convention if that is wanted.
- NordSpace row URL corrected to nordspace.ca (the .com is a stale template). The .ca TLS failure was reproduced with OpenSSL 3.6.3, LibreSSL curl, Python urllib and WebFetch, so it is a Webflow bot filter rejecting non-browser clients, not a local TLS stack problem.
- Starlab Space: the bare domain starlab.space is now a GoDaddy for-sale parked page. The live site is starlab-space.com. If the dashboard radar card links to starlab.space, that link is dead.
| **T. Rowe Price** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **AT&T Business** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Amazon Leo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Vaya Defense & Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **NewOrbit Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Genesia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Tenchijin** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **iQPS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Deutsche Telekom IoT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **stc group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Graviron Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-12 |
| **Office of Energy Dominance Financing (EDF/LPO)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Southern Company** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Pattern Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Westinghouse** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Ford** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Solyndra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **ARC Ride** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Carrum Mobility** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Molten Salt Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Jaipur Robotics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Rebaba** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Circolife** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **FRYTE Mobility** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Veridue AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **DigitalPaani** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Elia Transmission Belgium** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Anesco** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Siltworm** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **ENERPARC AG** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Molten Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Shine** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Fortum** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Jet Zero Australia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Carbon Neutral Fuels** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-14 |
| **Space42** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-15 |
| **Elveo Mobile** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-15 |
| **Mitsubishi Heavy Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-15 |
| **ColliMate Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-15 |
| **The Fermi Explorer Mission** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-15 |
| **Brightband** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-16 |
| **Mistral** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-16 |
| **Ecosmic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-17 |
| **Dassault** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Argo Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **EQT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Mazama** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kanin Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LineVision** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Branch Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Nomos** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CorePower Magnetics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MCatalysis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ferm Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Depotcharge** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **PyroCCS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Heron Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Tavion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BioValue** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kanadevia Inova** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Wittington Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Vantor** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Quantum Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Airbus Defence and Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SEOPS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Virgin Galactic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ATMOS Space Cargo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astrobotic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Reflect Orbital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CesiumAstro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astrolight** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AeroVironment** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Interlune** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ElevationSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **PlanetiQ** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Satlyt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astroscale** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Venus Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Bellatrix Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kratos Defense & Security Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Seraphim Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Unibap** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SWISSto12** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbital Matter** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Marlan Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Xoople** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Varda** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Energy Aspects** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AstroForge** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Juno Propulsion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **T-Minus Engineering** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Remondo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **OQ Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MinoSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **R-Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Tumbleweed** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ISISPACE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Weather Stream** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Beyond Gravity** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NUVIEW** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ovzon** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ArkEdge Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kratos Defense and Security Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Skyroot Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Optera** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **FLEXELL SPACE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Instinct Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Symphony Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lunar Forge** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ACME Solar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hadrian** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Frontier Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Southern Launch** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Paragon Space Development** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fortastra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TransAstra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lynk Global** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hydrostor** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LandSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **All Points Logistics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Blue Canyon Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sedaro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Proteus Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kall Morris** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Voltus** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sage Geosystems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kongsberg NanoAvionics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Nightwing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **PiLogic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **City Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **The Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Neumann Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbotic Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Edge Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **KSAT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lockheed Martin Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Quaise Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Greenvolt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Apollo Atomics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Swift Current Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **InspeCity** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LambdaVision** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Gravitics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Galactic Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Creotech Instruments** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kreios Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **HyImpulse Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **HyPrSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **X-Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Holtec** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Bluecore Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aukera Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Tesla** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sirius Space Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| ~~HEO~~ | https://heo.breezy.hr/ | Payload intel mention; on the outreach radar pipeline. Payload 2026-09-22: closed a $25M Series B led by Beaten Zone VP, 50+ sensors on orbit as hosted payloads, tripling revenue and hiring | VERIFIED 2026-09-22, added to companies.yaml (heo.breezy.hr, 7 open roles across Sydney and Arlington VA) |
| **Maverick Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Icarus Robotics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ispace US** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Emerald AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sceye** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Pachama** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Array Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AXA Digital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Telespazio Ibérica** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MethaneSAT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CTrees** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Taylor Geospatial** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Syngenta** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sarvam** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Enagás** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbital Eye** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Magellium Artal Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LEAP** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **WarpWare** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lonestar Data Holdings** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Verizon / T-Mobile / AT&T** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Blacknight Space Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aireon** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **OHB Space UK** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Eta Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Potomac Database Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ThinKom** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Solestial** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Zenk Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **QuesTek Innovations** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NOVI Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spartan Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SITAEL** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **OHB Czechspace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Digantara** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Preligens** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aitech Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Stellar Alpina** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Markets** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Applied Aerospace & Defense** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **American Airlines** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Archangel Lightworks** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Solar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Observable Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hermeus** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Revolv Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TelePIX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SFL Missions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Argotec** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SparkSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sutherland Spaceport** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Denmar Technical Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Alen Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Infinite Orbits** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Vortex-io** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Esper** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Arkadia Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Pilot Photonics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TerraSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Tilebox** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Applied Atomics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Forge** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Calian** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **EDGE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sky Perfect JSAT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rocket One** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **STMicroelectronics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astroport Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Photocentric** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AMG Critical Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Jio Platforms** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spark Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SPACEBEL** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **HENSOLDT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ubotica Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ANT61** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Vyoma** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SpaceComputer** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SHIELD SPACE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Verde Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **QOSMIC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fleet Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbital Composites** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Nebex** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Honeywell Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RSAT Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Neo Space Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ImageSat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MSCI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Changguang Satellite Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Solstar Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rakuten Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ravee Optics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hongqing Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sybilla Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **EMXYS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NearSpace Launch** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Novaspace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Auxilium Biotechnologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BioOrbit** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Outpost Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Pulse Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NGC Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Parabilis Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **DayOne** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NScale** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fervo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Proxima Fusion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hippo Harvest** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fleek** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Axle Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **e-peas** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hephae Energy Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Bohr Energie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fuchs & Eule** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Polysense** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Dogtooth Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aardaia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Porelio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Milo Drive** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Wildfire Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **GIGA Storage** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Opdenergy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **General Fusion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **IPoint** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Harmony Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lemvig Biogas** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **United Solar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Changguang Satellite Technology Co** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spire** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spinifex Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Black Sky Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Northrop Grumman Australia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lockheed Martin Australia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kongsberg Defence Australia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Earth Daily** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Draper** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Norway** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SpaceIQ** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **VXB** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Frontier Airlines** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **KULR Technology Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Canadensys Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Satellite Orbital Access and Removal** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Antaris** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **EDGE Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Airbus Netherlands** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AgniKul Cosmos** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Dhruva Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Martin Materials Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rize** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Applied Computing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NxLite** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Gridcog** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **E3 Electric.Ai** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hyperion Robotics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BiofuelCircle** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Visibuilt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Optiflux** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NextGO Epi** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BZero Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **StratX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Masdar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **OMV** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TotalEnergies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Positive Zero** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Blueleaf Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **PureSky Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Carbyon** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CATL** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Stryten Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Airhive** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Verdane** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **deltaVision** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rogue Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LegendSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Extellis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Planet Labs UK** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **bluShift Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Florida** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LEO Biosciences** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RootMatrix Bio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **The Skyway Organization** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ORiS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **KBR** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space VC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Type One Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MDA Space UK** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rivada Space Networks** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Puli Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Deloitte** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Zenno Astronautics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spectra Studios** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Whipsmart Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Contrivian** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Trimble Military and Advanced Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **DigitalBlast** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Cyberspace Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **QuantX Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Holland & Knight** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **U.S. Electrodynamics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Unibap Space Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CuspAI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Asuene** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Greenjets** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MoA Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Phytokana Ingredients** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Circular Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CullBeck** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Raydean** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Plantopia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Contact BioSolutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TaiSan** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aampere** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Fidra Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AMPYR Distributed Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lug+Carrie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Prevalon Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Secaro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Royal Uranium** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **HAMR Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Globalstar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SES Space & Defense** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Outlier Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aalyria** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Honeybee Robotics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Phoenix Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Slooh** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Broadside** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Stars Harmony** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Genesis Space Flight Laboratories** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **All Point Logistics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Vermeer** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Advanced Rocket Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aqtar Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Revoy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Nuclear Turbines** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Quercus Biosolutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **FAST Metals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Agscent** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Apolownia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Enexis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Grenergy Renovables** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Gotion Power Morocco** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SustainCERT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SDP Energie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Varta** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **JFE Steel** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hughes Satellite Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AE Industrial Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rocketdyne** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbital Sentry** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Neuraspace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Outpost** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Rubicon Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Frontgrade** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Endeavor Optical Networks** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Systems & Technology Research** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Moog** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SpeQtral** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orienspace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Starbase Europe** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **HispaSat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **IonQ** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **United Semiconductors** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Deepfire** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astroscale US** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Base Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Mariana Minerals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ore Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Advanced Electric Machines** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Matel Motion and Energy Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Plantible** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Critical Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BioScout** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MaintainX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ENTACT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NexTC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sono Motors** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Energy Dome** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Invinity** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CMBlu** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **XL Batteries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Terraflow Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RWE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Siemens Gamesa** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Mosaic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Bimbo Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Intermap Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **PCI Geomatics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Verisk** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **McKenzie Intelligence Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Schneider Electric** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **IENAI SPACE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Wildstar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **VinSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Exosat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Omnispace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Cursor** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Jariet Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Gravitilab Aerospace Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Amazon LEO for Government** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Alva** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Standard Nuclear** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **BWXT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Oklo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Deployable Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aalo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Nano Nuclear** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Terra Innovatum** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Hadron Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Deep Fission** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NuCube** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Yulu** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ranchbot Monitoring Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AGent Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Riven Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Inaara NeoFoods** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **European Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Global Advanced Metals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **5E Advanced Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Aegeus Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **LEAP India** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Dynatec Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Kinertic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Electric GT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Genomatica** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **WovenEarth Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Energy Capital Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **NEOM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **De Nora** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **P2H2** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Thyssenkrupp** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space Angel** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Eoptic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sierra Nevada** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Auriga Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Letara** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Antares Nuclear** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **EO Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Method Security** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ThinkOrbital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Castelion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Eartheye Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Phantom Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Xingkan Jiuzhou Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Spherical Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Deep Blue Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Also.** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ampaire** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sonic Fire Tech** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RockRose Risk** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Companion.energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Computomics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Oceanloop** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Oshen** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **GreenJoules** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Mafix** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SnerpaPower** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Key Capture Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Power Info** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RenuTrak** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Georgia Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Plug Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Shine Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **OrbitAID Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Star Catcher Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Shield AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **VEOWARE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Lonestar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Odin Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Arkisys** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Ethos Space Resources** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Tendeg** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Miratlas** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **RIDE!** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Sarmony** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Addvalue** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Cesium Astro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Astrum Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Space One** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Phi Earth Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Telespazio France** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TraCSS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MDA Space LaunchPad Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Diffraqtion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Presidio Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **SES Satellites** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AnalySwift** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Gatik** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Airbound** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Voya Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Matter Motors** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Breedr Impact** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Vitalfluid** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Certain Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **TerraBlaster** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **MAASH** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CarbonStrong** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **AmpIn Energy Transition** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **CF Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ElectraLith** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Heidelberg Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Physical Superintelligence** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Velocity Government Relations** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Teledyne Space Imaging** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Orbion Space Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Canopy Aerospace & Defense** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Quindar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Yank Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Seraphim** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ispace-EUROPE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Eutelsat OneWeb** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **ST Engineering iDirect** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-21 |
| **Arkwright Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-23 |
| **SpinLaunch** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Meridian Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Astro Digital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Aethero** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **GomSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Sternula** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **StandardX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Cura Climate** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Metris Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Xpansiv** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **EnviCore** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Metycle** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Newcleo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **ONE Nuclear Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Hero Motors Limited** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Commonweal Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Blue Earth Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Energy Revolution Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **BlueOrchard** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **xAI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Crusoe** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **CGI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **TakeMe2Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-09-29 |
| **Z-Trak Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-03 |
| **Nokia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-03 |
| **Honda** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-03 |
| **Skyrora** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-03 |
| **AMD** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-03 |
| **Thrusters Unlimited** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Simple Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Reverion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Hertha Metals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Novele** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Arkea Bio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Sun King** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Daedal Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **NOX Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **VoltaBack** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Cotierra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Lydian Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Northland Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **atNorth** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Vector Renewables** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Searles Valley Minerals Operations** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Zero Infinity Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Bramble Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Mesabi Metallics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Stegra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **TerraPower** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **INEOS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Virtus Solis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Brae Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **LEGO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-05 |
| **Turkish Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-06 |
| **Roketsan** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-06 |
| **Karman Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-06 |
| **Picogrid** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-06 |
| **Azista Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-06 |
| **ArbaLabs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **Space & Bean** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **RapidFort** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **Orbital Robotics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **Xona** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **Korea Advanced Institute of Science and Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-07 |
| **Firefly's SciTec** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-08 |
| **Mission Control** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-08 |
| **Linse Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-08 |
| **Kapta Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-09 |
| **Golbriak Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-09 |
| **EQT Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-09 |
| **Tenerife** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-09 |
| **GridCARE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **Camus** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **Compass Datacenters** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **Verrus** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **Portland General Electric** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **SemiAnalysis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-10 |
| **LGND** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-12 |
| **VITO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-12 |
| **Element84** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-12 |
| **Balerion Space Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Firestorm Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Bedrock** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Equatorial Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Andrenam** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Jena-Optronik** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Grain Management** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **EarthPulse** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **SpaceForest** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **NorthStar Earth & Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Type One Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **VEIR** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Parallel Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Helical Fusion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **VoltR** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Reclinker** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **BloomX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Mana Battery** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Blaze Energy Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Edonia** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **hexafarms** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Neela Biotech** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Finches** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Elvy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **MaxSolar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Accelergen Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Rensa Filtration** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Smartcar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **10DQ** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Greenhome Specialties** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **NABVENTURES** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Oraseya Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Autodesk** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **80 Acres Farms** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Critical Metals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Infinium** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **Suzuki** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **BYD** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-13 |
| **In Orbit Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **Orca Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **JAOPS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **Universidad Catolica Boliviana San Pablo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **Sinergise Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **ALTEC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-14 |
| **Omspace Rocket and Exploration** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-15 |
| **RATLOG** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-16 |
| **ClearSpace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-16 |
| **Aliena** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-16 |
| **Cosmochute** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-16 |
| **Inflection Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-16 |
| **Lux Aeterna** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Mission Control Space Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **UKSA** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Solar Foods** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Forbes-Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **1Komma5°** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Rabot Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Holyvolt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Switched Source** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **EPYR** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **HyLight** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **CarbonFarm Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **NEU Battery Materials** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **RX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Giraffe Bio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Ambio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **OlsAro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Molagri** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Deriva Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Concord New Energy Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **New Brunswick Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Connexin** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Cold Solutions Rwanda** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **CoTec Holdings** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Envoy Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **FlowCellutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Daisy Lab** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Zembl** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Bold Renewables** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Qcells** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **44.01** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **AENU** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Cloover** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Hometree** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-19 |
| **Reaction Dynamics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **Meridian International Center** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **SPACEAIMS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **KP Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **OXG Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **OHB System** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **UARX Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-20 |
| **HPE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **KIOXIA** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **Grok** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **Space Robot** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **Project Omega** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **The Institute for a Resilient Space Economy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **Anywaves** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-21 |
| **ClimateAi** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **MARS Energy Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **NextEra Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Normative** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Sinxbot** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Atombeam** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Space Nuclear Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Meissa** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Atomic-6** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Dassault Aviation** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-22 |
| **Zero Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **InTrack** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **Slingshot** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **Akkodis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **Marble Imaging** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **Odysseus Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-23 |
| **Colare** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-26 |
| **Ariane 6** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-26 |
| **JHUAPL** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-26 |
| **CSG** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-26 |
| **Google DeepMind** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-26 |
| **Elax Energie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Optivolt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Hephaestus Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **IMIO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Veckta** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Pascal** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Linkener** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Pivot Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Navitas Solar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Lodestone Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Forge Nano** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Allplants** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **H2O Degree** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Sonnen** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Inovia Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Nauta Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Shell** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Equinor** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **Viridi** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **MP Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **OSMOS X** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-27 |
| **AstroAnalytica** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Goonhilly** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Magdrive** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Mutable Tactics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Third Planet Orbital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Space Mobility** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Astroscale UK** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Atelerix** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Craft Prospect** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Vector Photonics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Alpha Impulsion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **OSCPS Motion Sensing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-28 |
| **Equatys** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-29 |
| **Terrestar Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-29 |
| **ThrustMe** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-29 |
| **Auria Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-29 |
| **NUO Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-30 |
| **MuRay** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-30 |
| **Enabled Intelligence** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-10-30 |
| **Deutsche Bank** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Testnor** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Norse Navigation** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Rift Dynamics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **ESI Motion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Kongsberg Satellite Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Morehead State University** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **CNES** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Ligado Networks** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Concordia University** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Pixxel Federal** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Stellar Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-02 |
| **Group14 Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Emvolon** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **DMC Biotechnologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Volare** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Concretene** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Symx.ai** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **BioLumic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **illumion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Plasma2X** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Zerow** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **NoorNation** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Integriculture** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Scatec** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Fourth Partner Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Okra Solar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **EnerSmart Storage** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **OnPath Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Quantum Building Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Meadow Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **5YES!** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Ara Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Sosteneo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Nth Cycle** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Controlled Thermal Resources** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **QuantumScape** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Lordstown** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Nikola** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Vertiv** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Mirion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Archaea** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Purmo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Altus Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Spring Valley** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **NuScale** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Eagle Nuclear** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Fortera** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Aether Fuels** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **NiSource** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **SoftBank** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Interstellar Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Gebruder Weiss** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-03 |
| **Launcher** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-04 |
| **Intella** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-04 |
| **Spacemanic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-04 |
| **Global Enterprise Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-05 |
| **Qualcomm Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-05 |
| **Star Vision** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-05 |
| **PAVE Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-05 |
| **Cosmoserve Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-06 |
| **Azista Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-06 |
| **Pierson Ferdinand** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-06 |
| **Arrow Science and Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **ispace-U.S.** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Harbinger** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Humble** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Vaeridion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **FluoRok** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Green Voltis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **NON.energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Two Point O Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Atmospheric AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **altM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Econili** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Viridi CO2** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Return Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Lightyears** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Aquatic Labs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Waste Absolute** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Gulf Energy Development** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Edko** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Creandum** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Array Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Shoals Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **DTE Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Walmart** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Revolution Wind** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-09 |
| **Lyra Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-10 |
| **Rakuten AST** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-10 |
| **Aurex** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-10 |
| **BT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-10 |
| **Kuaizhou Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-10 |
| **NeuralSat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **OwlO Cloud** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Bayern-Chemie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Nitride Global** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Karman Line** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Space Machines Company** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Simera Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-12 |
| **Sagittarius Logistics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Nova Threshold** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Felicis Scout Fund** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Ingenuity VC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Space Venture Studios** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Masten Space Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Outlook Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Trusted Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Falcon ExoDynamics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Gatehouse Satcom** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Satlab** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Astrobase** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Obruta Space Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Resonate Testing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **SpaceMD** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **BRPH** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Oceaneering International** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Scanway Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Redwire Defense Tech** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-13 |
| **Aptos Orbital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Serco Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **QinetiQ** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Booz Allen Hamilton** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Peerless Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **ISRO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Roscosmos** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Optics11** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Coreshell** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Intergrid** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Atomarine** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **TriPica** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Lucidome Bio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Aimer Farming** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Delorean** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **IntelliSmart Infrastructure** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **RelyEZ Energy Storage** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Just Climate** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **OPG** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **CNNC** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Bloom Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **California Resources** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Sublime Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **KKR** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Tokyo Gas** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Tapestry** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Vexcel** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **CoStar Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Kazakhstan** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-16 |
| **Portal** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Ramon.Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Micron Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Ingrasys** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Asynchronics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **NewSpace Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **NTT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Trinzic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **Blackswan Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **PYXALIS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-17 |
| **The Radiation Team** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **CUBECOM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **QASCOM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Cosmo Bee** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **EDGX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **DeepSat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **ABB** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **HEMERIA** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Spargo Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Lukasiewicz Institute of Aviation** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Nammo UK** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Radian Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-18 |
| **Eutelsat Network Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **SUAS Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **MBDA Deutschland** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **Common Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **LSAS Tec** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **SpaceDreamS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **i2CAT Research & Innovation Centre** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-19 |
| **RBC Signals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **Washington Harbour Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **Outpost Mission Services** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **AscendArc** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **Satelogic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **Dominion Dynamics** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **Kayhan Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-20 |
| **AIKO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Turion Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Texas A&M** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Halter** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **ProducePay** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Tropic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Orbem** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **ArkeaBio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **InSoil** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Stark Future** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **General Flash** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Pulpex** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Bedrock Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Traitomic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Holosolis** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Darcy Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Aarden AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **HoriZn** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Nomadic Drones** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **esVolta** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Pathfinder Clean Energy Limited (PACE)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Recove** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **AM Nutrition** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Polarium** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Social Investment Managers & Advisors (SIMA)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Reinova Partners** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Enphase** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **Climeworks Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-23 |
| **WISeSat.Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-24 |
| **Space-Eyes** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-24 |
| **Korea Aerospace Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-24 |
| **EpochGeo** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **Cerberus Capital Management** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **Myriota** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **Gulf Space Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **xOrbita** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **Momentus Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-25 |
| **Sector88** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **K&S I&C** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **SATIM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Walker in Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Space Systems Command** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Beijing Jingdun Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **KTSAT** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **SenseNet** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Starforge** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **ARK Capture Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Synature** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Zin Boats** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Good Heat** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Ainwater** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Alterra** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Energy Vault** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Bcomp** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Minera Altair** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **GEF Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Lok Capital** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Europa Fusion Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **CoreWeave** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **Nebius** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-11-30 |
| **General Dynamics Mission Systems** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **Eycore** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **Radiant Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **Core AI Holdings** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **Skeyeon** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **Space Tango** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-02 |
| **KMI Space** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-03 |
| **Wheere** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-03 |
| **Telesat Government Solutions** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-03 |
| **ParsecAerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-03 |
| **VXB Aerospace** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **SATELYX** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **Cisco** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **Tyvak International** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **Helio** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **Berlin Space Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **SkyLabs** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-04 |
| **Reonic** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Valternative** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Yingong Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Mysa** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Thermosphr** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Newtwen** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Active Surfaces** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Re-Twin Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **PCG Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **ib vogt** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Freyr Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **my-PV** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Ambienta** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Planet A** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **TerraWave** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Global Laser Enrichment** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Chery** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-07 |
| **Astrion** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-08 |
| **Smartfin Space & Defence Fund** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-08 |
| **InspeCity Space Laboratories** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-08 |
| **Broadwing Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Low Carbon Infrastructure (LCI)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **ADM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mitsubishi Heavy Industries (MHI)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mitsubishi Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mizuho Financial Group** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mitsubishi UFJ Financial Group (MUFG)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Entropy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **NET Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Rivan Industries** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **ChainCraft** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Burro** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Holiferm** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Beebop** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Hubber** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Aquafortus** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Cloud Energy Cube (yun neng mo fang)** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **MINML** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Electrogenos** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **WAVR Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mercury Computing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **EarthEn Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **ARKLE Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **AMEA Power** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Modern Mill** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Ecozen** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **EH Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Formbay** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Solengie** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **LG Energy Solution** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Nuclearelectrica** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Jilin Connell** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **Mitsui Chemicals** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-15 |
| **iSEE** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-16 |
| **Matterwave Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-16 |
| **CLS** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-16 |
| **Bridgestone** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-16 |
| **Tensorfield** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-19 |
| **Beewise** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-19 |
| **Blackhorn Ventures** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-19 |
| **Currence** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-19 |
| **Crux** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Catharos** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **BEO** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Savitar Enterprises** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **AI Clearing** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Qvantum** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Candela** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Trella** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Rhinoflux** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **nGrid Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **TerraFerno** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Arevon Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Yanara** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Apex Clean Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Ashtead Technology** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **LIS Technologies** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **FOR EV** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Flux XII** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Galileo Empower** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Ortus Energy Ireland** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Octopus Energy** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **GM** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Zanskar** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Real Ice** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Capella** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
| **Safran.AI** | | Payload intel mention; on the outreach radar pipeline | probes missed 2026-12-21 |
