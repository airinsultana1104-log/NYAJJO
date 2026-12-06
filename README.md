# NYAJJO
AI fair-price and safe-produce platform for small vegetable farmers and consumers in Bangladesh, piloting in Jhikargacha, Jashore with potol, green chilli and cabbage/cauliflower (Aethermind 2026).

## Problem
In Jashore, farmers grow the food, but the long chain in the middle keeps much of the money.
- No buyer commits to a price before the market: farmers learn the price only at the haat, and taking the crop back costs more in van fare and spoilage, so they sell at whatever they're offered.
- Stuck with the nearest buyer: farias and beparis keep a margin and the arat takes about 10% commission (or ৳2–5 per kg); distant arats and Dhaka's Karwan Bazar, which often pay more, are out of reach.
- No weighed receipt: trade is mostly verbal, so prices can change at will.
- Consumers can't trust safety: there is no way to know when the crop was sprayed or if it was tested.

"Even 1 taka more makes a big difference." — Potol farmer, Jhikargacha (NYAJJO phone survey, Nov 2026)

## Solution
NYAJJO gives every farmer a fair price before they sell, and a safer chain to the city.
- Layer 1, for every farmer: each morning, an SMS or a Bangla voice call (IVR) tells the farmer which nearby market will pay the most after van fare. It works on a basic phone; no smartphone or internet needed.
- Layer 2, a verified chain to Dhaka for pilot lots: a Karwan Bazar aratdar offers a price in the morning and the farmer decides by noon. The payment is locked in escrow, and the lot is weighed at the village hub with an SMS receipt.
- The farmer gets an SMS weight receipt and 70% cash at the hub; the rest comes when the buyer scans the QR.
- Fee: 2% from the farmer + 3% from the buyer, only on chain sales. Price SMS stays free.
- Safe spraying: after each spray, the farmer gives a missed call and says the crop and pesticide on an IVR call. NYAJJO replies with the safe harvest date. Lots harvested after the PHI get a 🟢 "PHI kept" badge (no price premium), checked by random lab tests.
- Consumers scan a QR to see where and when the lot was picked, and whether it was tested.

## Team
- Airin Sultana Shithil – Team Lead & Technical Lead – Product, Research & Core Development
- Sadia Sultana – Assistant Technical Lead – AI & Software Development
- Nasrin Sultana Rima – QA & Research Lead – Testing, Debugging & Surveys

## Data sources
- AgriPriceBD daily vegetable price dataset, Mendeley Data, CC BY 4.0 – https://data.mendeley.com/datasets/bkmxnrn3hn
- Department of Agricultural Marketing (DAM), Govt. of Bangladesh – Dhaka weekly retail, Dhaka wholesale and Khulna daily retail price reports, (Chili,pumpkin,potol,brinjal,cabbage/Cauliflower),Oct-Nov 2026 – https://dam.gov.bd
- Open-Meteo Historical Weather API (CC BY 4.0) – https://open-meteo.com
- Bangladesh Bureau of Statistics (BBS), Yearbook of Agricultural Statistics of Bangladesh 2025 – https://bbs.gov.bd
- Google Maps (road distance and drive time)
- Post-harvest loss studies (World Bank, Ministry of Agriculture, BARI, BAU)
- DAE registered pesticide lists (up to 81st PTAC, 2024) and PPW database
- Bangladesh Agriculture Census 2019 (BBS) – farm household numbers
- CPD, State of the Bangladesh Economy FY2025-26 (via The Business Standard, 4 June 2026) – green chilli +116% farm to retail
- Bangladesh Trade and Tariff Commission (2025) – tolls and market fees
- Review of pesticide residues in Bangladeshi vegetables (PMC, 2023)
- Codex Alimentarius pesticide residues database (MRLs) – https://codex.fao.org/codex-texts/codex-online-databases/pesticides-residues
- NYAJJO field survey, Jhikargacha (Nov–Dec 2026): phone interviews with 9 farmers; no names or phone numbers published

## AI tools used
- Claude (research and planning)
- Claude: extracted DAM, BBS and Census PDF data into Excel sheets, found post-harvest loss sources and built the loss table, and turned the DAE pesticide lists into Excel tables. All values checked by the team.
- Claude: extracted Codex MRLs into an Excel table, entered survey transcripts into the survey sheet, and helped draft the survey questions and project document. All checked by the team.- Claude: extracted Codex MRLs into an Excel table, entered survey transcripts into the survey sheet, and helped draft the survey questions and project document. 
- Claude helped find pesticide test options and lab fees (BFSA Lab Repository); the team checked them.
- Claude helped find SMS/IVR prices; the team checked the sources and the calculationClaude helped find SMS/IVR prices; the team checked the sources and the calculation
- Claude helped turn our competitor research into a table; the team collected the sources.
- Claude helped build the fee calculation (formulas, crop-weighted price from our DAM price data) and found the truck-fare source; the team set the inputs and checked the results.
- Claude helped draft the video script (idea and story by Airin), the Lean Canvas illustrations, diagrams and formatting. Airin edited and built the Lean Canvas.
- Intro motion graphics and video editing (timing the slides to our voices) made with Claude. All voices are the team's own.
## License
## Round 1 submission
- Live mockup: https://airinsultana1104-log.github.io/NYAJJO/
- Lean Canvas (PDF): <Drive link>
- Video: <YouTube link>
- Status: research and mockups only; the prototype is built 11–20 Dec.

## Mockup screens
![Farmer phone: price SMS, order and spray log](Mockups/1-farmer-phone.png)
![Hub agent dashboard](Mockups/2-hub-dashboard.png)
![Dhaka buyer portal](Mockups/3-dhaka-buyer.png)
![Consumer QR page](Mockups/4-consumer-qr.png)

## Round 1 submission
- Lean Canvas (PDF): <Drive link>
- Video: <YouTube link>
- Status: research and mockups only; the prototype is built 11–20 Dec.