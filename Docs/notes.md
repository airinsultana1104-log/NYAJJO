# Project notes

## Team
- Airin Sultana Shithil – Team Lead & Technical Lead
- Sadia Sultana – Assistant Technical Lead
- Nasrin Sultana Rima – QA & Research Lead

## Price data (AgriPriceBD)
- Files: green_chilli.csv, cucumber.csv, sweet_pumpkin.csv (kept outside the repo until Dec 11)
- Dates: 7/22/2020 to 6/4/2025
- Columns D–G: wholesale price minimum, wholesale price maximum, retail price minimum, retail price maximum
- Price often stays the same for many days (likely copied forward)
- Cauliflower is not in this dataset (check DAM)

## Problem evidence
- CPD: green chilli farm-to-retail markup 116%, onion 87%
- Source: The Business Standard, 04 June 2026 – https://www.tbsnews.net/bangladesh/middlemen-push-green-chilli-prices-116-onion-prices-87-cpd-1453926
- Use: pitch slide 1 (problem)
## DAM price check (27 Nov)
- Dhaka weekly retail, Dhaka wholesale and Khulna daily retail PDFs, Oct–Nov 2026 (kept outside the repo until Dec 11)
- Dhaka weekly retail has only chilli and pumpkin; Khulna is used as a proxy for Jashore
- Nov: Dhaka chilli wholesale → retail markup 64–100%
- Khulna retail ≈ Dhaka retail; pumpkin is cheaper in Dhaka than Khulna (supports routing)
- No farm-gate price on DAM site: get it from the Jashore field survey + news
## Jashore market directory (DAM, 27 Nov)
- Jashore district: 8 markets listed across 4 of 8 upazilas (haat days, type and counts are empty)
- Pilot: Jhikargacha, 1 market (Jhikargachha Bazar); next: Navaron Bazar (Sharsha)
- Scale path: Jhikargacha → Jashore district → Khulna division
- Full list kept outside the repo until Dec 11
## TCB check (27 Nov)
- TCB site: no current daily price file for our crops; DAM Dhaka retail used instead
## Weather data (27 Nov)
- Open-Meteo historical weather, Jhikargacha (23.10, 89.10), daily, 2020-07-01 to 2026-11-25
- Variables: max/min temperature, precipitation, rain
- File kept outside the repo until Dec 11
## BBS Yearbook 2025 (28 Nov)
- Jashore 2024-25 production: pumpkin ~13,300 t, tomato ~6,100 t, chilli ~3,400 t, cucumber ~3,250 t
- Cauliflower: use 2023-24 (~8,860 t); 2024-25 shows a nationwide jump
- Rough market size (4 crops, Jashore): ~Tk 110 crore/year (production × farmer price)
- Farmer monthly price swings a lot (tomato ~128 Tk/kg in Oct vs ~11 in Mar): supports forecasting
- Chilli is listed under spices (Table 3.4.x)
- File kept outside the repo until Dec 11
## Agriculture Census 2019 (28 Nov)
- Bangladesh: 16.88 million agricultural households
- Jashore:390,431; Jhikargacha: not found in report
- Small/marginal farmers: 91.7%(BD)/90.7%(Jashore)
- Use: TAM (Bangladesh) → SAM (Jashore) → SOM (Jhikargacha pilot, 50–70 farmers)
- Files kept outside the repo until Dec 11
- Nov 29: Checked road distance and drive time from Jhikargacha Bazar to Barabazar (Jashore), Karwan Bazar (Dhaka) and Sonadanga (Khulna) on Google Maps, night and day. Data kept outside the repo until Dec 11.
- Nov 29: Collected post-harvest loss sources for chilli, cauliflower and cucumber (World Bank 2025, Ministry of Agriculture 2024, BARI, BAU). Data kept outside the repo until Dec 11.
- Nov 29: Collected registered pesticide lists (DAE, up to 81st PTAC, 2024; 2019 list with cancelled pesticides) and checked crops on the PPW database.
- Nov 29: Listed common pesticides and short-PHI/bio options (neem, spinosad, pheromone traps) with PHI per crop. Data kept outside the repo until Dec 11.
## Plan update after field survey (2 Dec)
- Phone interviews with 9 Jhikargacha farmers: most grow potol; none grow cucumber.
- Pilot crops changed to potol (pointed gourd), green chilli, cabbage/cauliflower (replaces chilli, cauliflower, cucumber). Older notes above used the old crops.
- Jashore grows ~13% of Bangladesh's potol (BBS 2024-25); potol added to the BBS and DAM files. Market size to be recalculated for the new crops.
- Potol, brinjal and cabbage prices added from DAM wholesale and retail reports (Oct–Nov 2026).
- Karwan Bazar aratdars did not share prices, so Dhaka wholesale prices come from DAM. Farmer-reported commission (faria/mohajon) is labelled "farmer-reported, n=9".
- Design changes: two layers (price advice for all farmers + verified Dhaka chain for pilot lots); morning aratdar offer, farmer decides by noon; weighed receipt by SMS at the hub; no price premium and no selling priority for badge lots; badge decided by a rapid test at the hub.
- Survey did not show which pesticides farmers use, so no fixed list: the farmer reports the pesticide by voice call, and NYAJJO gives PHI (DAE list) and MRL (Codex) for that pesticide and crop.
- Codex MRLs collected for 7 common pesticides x 6 crops; potol uses the Codex "fruiting vegetables, cucurbits" group. Chlorpyrifos and carbendazim have no current Codex MRLs. BFSA 2017 still to check.
- All data files kept outside the repo until Dec 11.
## Pesticide test plan (3 Dec)
- Cheap rapid cards (AChE, ~£12.6 ≈ 2,100 Tk/test, SensaFe) catch only organophosphates and carbamates; they miss cypermethrin, lambda-cyhalothrin and emamectin. So the pilot uses no rapid kit.
- Badge = PHI check: spray log matches the pesticide shop record and the harvest is after the PHI.
- Every 2 months, 10 AI-picked lots go to the SAU lab (3,000 Tk a sample, by pesticide group; BFSA Lab Repository) ≈ 15,000 Tk a month. Results take 10 days, so they audit the badge.
- A pyrethroid rapid kit (Bioeasy) is phase 2, once we get a quote.
## SMS and IVR cost (3 Dec)
- Bulk SMS: Alpha SMS (sms.net.bd) non-masking 0.40 Tk per SMS (1,500 Tk minimum recharge). BTRC floor price: 0.19 Tk per SMS.
- Voice/IVR: Teletalk Voice Broadcasting System, 0.72 Tk per minute (20 s minimum), supports keypad input; VAT extra.
- Pilot estimate: about 2,000 Tk a month (Layer 1 Bangla SMS for 60 farmers, voice calls, spray-log callbacks, receipt SMS).
- Sources: sms.net.bd/Pricing, teletalk.com.bd/vas/voice-broadcasting-system-vbs

## Competitor research (4 Dec)
- Checked 6 platforms from their own websites: iFarmer, Krishi Shwapno, Fashol, Agroshift, Deshifarmer, Khaas Food; plus DAM's government price lists.
- They buy produce, lend, or sell to consumers. NYAJJO does none of these: it gives every farmer a morning price for nearby markets and an optional chain where the farmer keeps the choice.
- Closest player: Fashol (hubs in Jashore since 2020), a possible partner.
- Government prices are not binding: TCB found markets nowhere near DAM's set prices (Dhaka Tribune).
- Full table: in the pitch deck.
## Fee check (3 Dec)
- Chain price: ~31.8 Tk/kg, crop-weighted from DAM Dhaka wholesale (Oct–Nov 2026), minus truck fare and a 3 Tk buyer margin. Shares (potol 40%, chilli 20%, cabbage/cauliflower 40%) are illustrative; cabbage prices are per piece, taken as ~1 kg.
- Volume: 14 chain farmers × 150 kg × 13 selling days ≈ 27,300 kg a month.
- Income (farmer 1% + buyer 3%): ~34,750 Tk a month.
- Costs: hub agent 0.5 Tk/kg, SMS/IVR ~2,000 Tk, lab tests ~15,000 Tk, bKash cash-out fees ~3,210 Tk, damage reserve ~4,340 Tk; total ~38,210 Tk.
- Result: ~3,500 Tk short a month, covered by the pilot grant. Break-even ~34,300 kg a month = a third farmer group (21 farmers).
- Truck fare: 5 Tk/kg budgeted; a full Jashore–Dhaka truck costs ~2.6 Tk/kg, ~8 Tk/kg with labour, sacks and brokerage (Prothom Alo, 2026).
- Not in monthly cost: advance fund (~50,000 Tk), hub cash float, staff, server (pilot grant).
## Fee update (5 Dec)
- Fee changed to 2% farmer + 3% buyer; farmer gain ≈ +2.4 Tk/kg (example). Numbers in the project document.