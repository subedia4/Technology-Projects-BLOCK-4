
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** : Microsoft Azure.
- **One digital platform** : Youtube

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---
## 1) Executive Summary: 

Microsoft's environmental reporting shows the scale of the challenge created by rapid data-centre expansion: in FY2025 its total market-based emissions reached 20.29 million tCO2e, while location-based Scope 2 emissions rose to 12.03 million tCO2e and company-wide energy use reached 37.46 TWh [1][2]. Microsoft nevertheless matched 100% of annual global electricity consumption with renewable energy and reduced owned-data-centre WUE to 0.27 L/kWh [1]. Its most impactful next step is to publish hourly, region-level location-based emissions and peak-day water demand, because annual renewable matching and average WUE can conceal when facilities burden carbon-intensive grids or water systems.

YouTube does not publish a separate footprint, so its impacts are embedded in Google's figures. Google's 2025 ambition-based footprint was 14.47 million tCO2e, mostly Scope 3, while its video infrastructure must transcode, store and distribute more than 500 hours uploaded each minute [8][11]. YouTube should make non-urgent transcoding and cache filling carbon-aware by default; this can shift flexible work to cleaner hours without delaying playback.

---

## 2) Case A — Data‑centre operator: <Operator name> : Microsoft Azure

### 2.1 What they report (energy, carbon by scope, water)

-Energy: Microsoft consumed 37,461,476 MWh (37.46 TWh) of energy in FY2025, up from 30,207,220 MWh in FY2024 [2].

Scope 1: Direct emissions were 170,887 tCO2e in FY2025 [2].

Scope 2: Location-based Scope 2 emissions were 12,030,556 tCO2e, compared with 2,707,428 tCO2e under the market-based method [2].

Scopes 1-3: Microsoft's reported total using market-based Scope 2 and its management criteria was 20,290,000 tCO2e, 25% above FY2024; Scope 3 remained the largest component [1].
Clean power: Microsoft says it achieved its target of matching 100% of annual global electricity consumption with renewable energy in 2025. It had contracted up to 40 GW of new renewable energy across 26 countries [1].

Water: Company-wide withdrawal was 13,266 ML and consumption was 8,170 ML in FY2025. Of these totals, 50% of withdrawals and 48% of consumption occurred in water-stressed areas [2].
Water efficiency: Owned-data-centre WUE averaged 0.27 L/kWh, 25% below the 2022 baseline and progressing toward a 40% reduction by 2030 [1]. Microsoft replenished 14,278,782 m3, exceeding its annual withdrawal for the first time [1].

### 2.2 LB vs MB in practice (2–4 sentences)

-Location-based (LB) Scope 2 applies the average emissions intensity of the grid where and when electricity is consumed. Market-based (MB) Scope 2 instead reflects contractual choices such as power-purchase agreements and energy-attribute certificates [3]. LB is therefore the more useful engineering view for choosing a region or scheduling time: placing demand on a carbon-intensive grid creates a higher near-term emissions profile even if certificates reduce the MB total [3]. Azure Carbon Optimization provides 12 months of emissions information by resource, resource type and location, plus recommendations such as shutting down idle resources or changing SKUs; however, its trend view reports Scope 2 Market rather than a real-time LB scheduling signal [4].

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)

-A low-carbon region is not automatically suitable for every workload. Interactive services need proximity for latency, data residency and resilience, whereas batch jobs can be shifted more easily; sending traffic farther also adds network energy and may erode the carbon benefit. Microsoft consequently recommends shifting non-urgent work across times or regions while keeping user-facing workloads close to users [5]. Cooling creates a second trade-off: evaporation-based systems usually consume more on-site water but less electricity than air-cooled chillers, while waterless cooling can increase grid emissions and indirect water use [6]. Annual WUE can also hide local stress. In the Potomac basin, summer data-centre water use can approach three times the annual average and peak-day use can be up to ten times the average, precisely when river flows are low and other demand is high [7]. Siting decisions should therefore combine hourly grid carbon, watershed stress, cooling mode and peak demand rather than optimize PUE or WUE alone.

---

## 3) Case B — Digital platform: <Platform name>:Youtube

### 3.1 What’s public (policies, metrics)

-YouTube does not disclose platform-specific electricity, emissions or water figures; reporting is consolidated within parent company Google. Google's 2025 ambition-based footprint was 14,473,100 tCO2e: 86,100 tCO2e Scope 1, 2,815,000 tCO2e market-based Scope 2 and about 11.6 million tCO2e Scope 3. The total rose 18% from 2024, mainly because supply-chain activity supported rapid business expansion [8]. Google aims to halve absolute combined Scope 1, market-based Scope 2 and Scope 3 emissions from a 2019 base year and reach net zero by 2030 [9]. It also aims to operate on carbon-free energy every hour on every grid by 2030; in 2025 it contracted more than 12 GW of new clean energy and operated its data-centre fleet at an average PUE of 1.09 [9]. These figures describe Google as a whole, not YouTube alone.


### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)

-YouTube's dominant work is video ingestion, transcoding into several codecs and resolutions, storage, recommendation and global delivery through caches. More than 500 hours of video were uploaded each minute in YouTube's published infrastructure account, and custom Video Coding Units improved transcoding compute efficiency by up to 20-33 times over its previous optimized CPU system [11]. A realistic next step is to keep latency-sensitive streaming local but schedule non-urgent higher-resolution encodes, analytics and cache pre-filling during lower-LB-carbon periods, subject to upload-publish deadlines. Research on a major video CDN found that carbon-intelligent cache filling reduced operational emissions by 13-64% while retaining delivery constraints, showing the potential of shifting background distribution rather than degrading playback [12]. Serving live streams from the nominally greenest data centre without considering network paths can backfire, so routing should optimize end-to-end data-centre and network emissions while enforcing latency limits [13].


### 3.3 Water awareness (3–5 sentences)

-YouTube runs on Google's first-party infrastructure, but Google does not allocate water consumption or WUE specifically to YouTube. Across Google, 2025 water projects replenished 7.7 billion gallons, equivalent to about 78% of freshwater consumption, while 87% of withdrawal came from sources assessed as having low or medium depletion/scarcity risk [10]. Google says it balances carbon-free energy and responsibly sourced water and considers air cooling or recycled water in high-risk locations [9]. Useful YouTube-specific disclosure would include annual and peak-day water consumption, watershed-stress weighting, WUE by serving and transcoding region, cooling mode, and the water impact of shifting work between regions.

---

## 4) Two concrete recommendations (≈150–200 words total)

- **For the operator**: For Microsoft Azure: During the next reporting cycle, publish a machine-readable dashboard with hourly or marginal LB grid intensity, owned-data-centre WUE, water source and peak-day withdrawal for each Azure region, with security-sensitive sites aggregated where necessary. Add these signals to Azure Carbon Optimization so customers can set deadlines, latency and residency constraints and automatically place flexible jobs in cleaner, lower-water-risk windows. This is feasible because Azure already exposes emissions by location and resource and Microsoft already tracks site-level electricity and water. It would turn annual disclosure into an engineering control and reveal peaks that annual renewable matching and average WUE hide.

- **For the platform**: For YouTube: Make carbon-aware scheduling the default for non-urgent transcoding, recommendation-model refreshes, analytics and cache filling, while retaining immediate first-pass encodes and nearby caches for user experience. The scheduler should use forecast LB intensity, end-to-end network emissions, water stress and a firm publication deadline, then report the avoided tCO2e and water impact. YouTube should also publish an annual platform-level footprint covering electricity, Scopes 1-3 allocation, viewing/transcoding intensity and watershed-adjusted water use. This would make progress verifiable instead of relying only on Google's consolidated totals.

---

## References (numbered list with links)
1. Microsoft 2026 Environmental Sustainability Report: Reporting on FY2025. 
Link
2. Microsoft 2026 Environmental Data Fact Sheet. 
Link
3. GHG Protocol Scope 2 Guidance. 
Link
4. Microsoft Learn: What is Carbon Optimization in Azure? 
Link
5. Microsoft Azure Well-Architected Framework: Sustainability design methodology. 
Link
6. Congressional Research Service: Data Centers and Water - Frequently Asked Questions (2026). 
Link
7. Interstate Commission on the Potomac River Basin: Data Centers and Water Use in the Potomac River Basin (2026). 
Link
8. Google 2026 Environmental Report: Reporting on 2025. 
Link
9. Google Data Centers: Operating sustainably. 
Link
10. Google Sustainability: Our operations. 
Link
11. YouTube: Reimagining video infrastructure to empower YouTube. 
Link
12. El-Zahr, Nathan and Zilberman: Carbon-Intelligent Content Scheduling in CDNs (2025). 
Link
13. Go with the Flow: Analyzing the Carbon Footprint of Green Streaming (2026). 
Link

