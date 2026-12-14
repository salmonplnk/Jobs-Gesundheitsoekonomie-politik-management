# Commercial performance of Plague Inc. and comparable pandemic-/zombie-themed strategy and simulation games (revenue benchmarks as of 14 December 2026)

**Reading notes for the report writer**

- All store, SteamSpy, VG Insights (VGI), Google Play, App Store and Companies House figures marked "retrieved 14 Dec 2026" were pulled directly from the respective public endpoints on that day. They are snapshots.
- "Official" = stated by the developer/publisher or in a statutory filing. "Third-party estimate" = modelled by a tracker (VGI, SteamSpy, Gamalytic, GameDiscoverCo, raijin.gg, GameSensor, AppTweak etc.). Third-party Steam revenue figures are **gross** (before Valve's cut, VAT and refunds) unless stated otherwise.
- "Own calculation" = my arithmetic on cited inputs; formula always shown.
- "Steam reviews" = the `recommendations.total` field of the Steam store API (matches SteamSpy positive + negative). VGI's review counts are higher because they also include reviews from key activations.
- Figures attributed to raijin.gg, gamerevenuedata and DataHumble were seen only in search-result snippets; those pages are client-rendered and could not be opened directly, and in some cases the tracker's identity is inferred from the snippet wording and result list. Treat them as low-confidence cross-checks.
- Where a finding says "via search summary", the figure comes from a search-result summary of the linked page rather than from a full read of that page.

## 1. Plague Inc. (2012) and Plague Inc: Evolved (2014/2016): players, revenue, pricing, team, budget, spikes, China removal, and the role of timing

### Takeaway
Plague Inc. is an extreme outlier: a sub-$5,000, one-founder-plus-three-freelancers game that reached #1 paid in the US within six days with no marketing in 2012 and now claims "over 190 million players"; the company behind it (11-14 staff) held GBP 21.5M of retained earnings at 31 March 2025, and its Steam version alone is estimated at roughly $18M-$45M lifetime gross. Most of the "players" are free Android installs (135.6M on Google Play), growth has flattened since 2022 (180M -> 190M in ~2.7 years), and the founder himself attributes a large part of the success to luck, an under-served niche in 2012 and two real-world outbreaks, so it cannot be used as a base case.

### Cited Findings

**Official player/download claims over time (Ndemic)**

- End of 2012: over 200 million games played; 15th most-downloaded paid iPhone game of 2012 in the US and one of the top 100 grossing US apps of 2012 — [PocketGamer.biz, 12 Mar 2013](https://www.pocketgamer.biz/feature/49231/plague-vs-pandemic-how-james-vaughans-ios-hit-plague-inc-took-the-market-from-its-inspiration/)
- 2014: Ndemic's report card is titled "Best Year Yet with 45 Million Infected!"; the game was the #3 best-selling iPhone game in the US and the #1 best-selling iPhone app in China in 2014 (the "45 million" wording is ambiguous: it is not explicit whether this is cumulative players or new players in 2014) — [Wikipedia, citing Ndemic's 2014 report card](https://en.wikipedia.org/wiki/Plague_Inc.)
- 2017: more than 100 million players across all platforms — [PocketGamer.biz](https://www.pocketgamer.biz/plague-inc-infects-more-than-100-million-players)
- 8 Mar 2018 (page shows 08.03.2018): Plague Inc: Evolved "has now sold over 2 million copies" across PC, PS4 and Xbox One (official; no platform split) — [Ndemic Creations](https://cdn.ndemiccreations.com/en/news/140-plague-inc-evolved-goes-double-platinum-with-2-million-copies-sold)
- 1 May 2019: "Plague Inc. has been downloaded by 120m people" (GamesIndustry.biz headline) — [Wikipedia reference list](https://en.wikipedia.org/wiki/Plague_Inc.)
- 18 Jun 2020: "over 130 million players" — [PocketGamer.biz interview with James Vaughan](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- May 2021: downloaded over 160 million times (Ndemic "Happy 9th Birthday" post) — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- May 2022: over 180 million players; described by Ndemic as one of the top five most successful paid mobile games ever (10th-anniversary press release) — [Game Developer press release](https://www.gamedeveloper.com/press-release/plague-inc-is-10-years-old)
- 6 Jan 2025: "over 190 million players"; one of the top paid iOS games of the year for the 12th year in a row — [Ndemic 2024-2025 report card](https://www.ndemiccreations.com/en/news/223-ndemic-creations-2024-2025-report-card-after-inc-is-out)
- 19 Dec 2025: among the top paid mobile games of 2025 for the 13th year in a row; #2 in Germany and Italy, #3 UK, #4 in USA, Brazil and Canada (paid charts); no updated player total given — [Ndemic 2025-2026 report card](https://cdn.ndemiccreations.com/en/news/246-ndemic-creations-2025-2026-report-card-after-inc-updates-and-plague-inc-outbreaks)
- 14 Dec 2026: the Steam store description still says "Over 190 million players have been infected by Plague Inc." (so no new milestone has been advertised in almost two years) — [Steam store page](https://store.steampowered.com/app/246620)

**Store metrics, retrieved 14 Dec 2026**

- Google Play (Plague Inc., free to download): 135,646,636 installs (Google's embedded install counter; badge "100M+"), rating 4.7, ~4.07M reviews — [Google Play](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US)
- iOS App Store (US): price $0.99, 168,716 US ratings, average 4.81, first released 26 May 2012 — [iTunes Search API](https://itunes.apple.com/search?term=Plague+Inc.&entity=software&country=us)
- Steam (Plague Inc: Evolved): list price $14.99; Early Access 20 Feb 2014, 1.0 on 18 Feb 2016; 60,790 Steam reviews; genres Casual/Indie/Simulation/Strategy — [Steam store](https://store.steampowered.com/app/246620)
- SteamSpy: 57,280 positive / 3,506 negative (94% positive), owners band 2,000,000-5,000,000, concurrent users 564; user tags include "Outbreak Sim" (1,588 votes) and "Zombies" (667 votes) — [SteamSpy](https://steamspy.com/app/246620)
- VG Insights (third-party estimate): 4,900,336 Steam units, $45,085,819 gross Steam revenue, 498,930 total wishlists; plus 338,830 PlayStation and 335,475 Xbox units — [VG Insights API](https://vginsights.com/api/v1/game/246620)
- Other trackers disagree strongly on Steam gross for Evolved: one lists $43.6M gross / $26.9M net to developer, another $12.9M gross "medium confidence" (both third-party; seen via search snippets, not verified on-page) — [gamerevenuedata](https://gamerevenuedata.pages.dev/games/plague-inc-evolved); [raijin.gg](https://raijin.gg/app/246620/Plague_Inc_Evolved)
- Own calculation (review-multiple method, see section 3 for the method): 60,790 reviews x 30 = ~1.82M units (range x20-x60: 1.22M-3.65M); x $14.99 x 0.65 = ~$17.8M gross (range $11.9M-$35.5M). Because Evolved launched in 2014, when the sales-per-review ratio was far higher, the upper half of that range is more plausible — inputs: [Steam store](https://store.steampowered.com/app/246620); multiplier basis: [GameDev Reports summarising GameDiscoverCo & Gamalytic](https://gamedevreports.substack.com/p/gamediscoverco-and-gamalytic-insights)

**Business model and pricing**

- iOS is paid ($0.99) and described by Ndemic as "one of the biggest paid mobile games ever"; Android listing is free to download (price 0 on Google Play); Steam is $14.99 premium — [iTunes Search API](https://itunes.apple.com/search?term=Plague+Inc.&entity=software&country=us); [Google Play](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US); [Steam store](https://store.steampowered.com/app/246620)
- Miniclip published the Android version from 2012 to 2022 — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- Revenue mix (June 2020): iOS, Android and Steam contribute "broadly similar amounts of revenue", topped up by board games, console versions and merchandise; over half of revenue came from non-English-speaking countries until the Chinese removal, with China the second-largest market — [PocketGamer.biz, 18 Jun 2020](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- "The Cure" expansion (launched 11 Nov 2020 on mobile, 28 Jan 2021 on PC) was free "until COVID-19 is under control" and cost $4.99 as of 28 Oct 2022 — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- Plague Inc: The Board Game raised $355,000 on Kickstarter and had sold over 35,000 copies by April 2019 — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- A new paid DLC (a new Special Disease Type) and a console update were announced for 2026; Plague Inc., Rebel Inc. and After Inc. joined Google Play Pass in 2025 — [Ndemic 2025-2026 report card](https://cdn.ndemiccreations.com/en/news/246-ndemic-creations-2025-2026-report-card-after-inc-updates-and-plague-inc-outbreaks)

**Team size and development budget**

- James Vaughan, then a 25-year-old strategy consultant, built it as a hobby and first game; development costs were "sub-$5,000"; he modelled the algorithms in Excel and hired three freelancers (programmer, graphics designer, sound designer); his stated goals were to release a game he was proud of and recoup costs — [PocketGamer.biz, 12 Mar 2013](https://www.pocketgamer.biz/feature/49231/plague-vs-pandemic-how-james-vaughans-ios-hit-plague-inc-took-the-market-from-its-inspiration/)
- Within three days, with no marketing, advertising or Apple featuring, it was the #1 paid game on the UK App Store; within six days #1 in the US on iPhone and iPad, where it stayed for two weeks — [PocketGamer.biz, 12 Mar 2013](https://www.pocketgamer.biz/feature/49231/plague-vs-pandemic-how-james-vaughans-ios-hit-plague-inc-took-the-market-from-its-inspiration/)
- Team in June 2020: eight people, no dedicated live-ops team; staff rotate between Plague Inc. and Rebel Inc. — [PocketGamer.biz, 18 Jun 2020](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- Ndemic Creations Ltd (UK company 07928565) statutory accounts, average number of employees: 6 (FY to Mar 2017), 8 (2018), 10 (2019), 12 (2020), 13 (2021), 14 (2022), 13 (2023), 12 (2024), 11 (2025) — [Companies House filing history, iXBRL accounts](https://find-and-update.company-information.service.gov.uk/company/07928565/filing-history)

**Revenue evidence (official filings and estimates)**

- No official lifetime revenue figure for Plague Inc. has been published; searches for Sensor Tower / AppMagic / data.ai lifetime estimates returned nothing citable — [PocketGamer.biz, 18 Jun 2020 (discloses no revenue figures)](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- Ndemic Creations Ltd files small-company accounts (balance sheet only, no turnover). Retained earnings (profit and loss reserves, i.e. cumulative post-tax profit left in the company after any dividends), at 31 March each year: 2016 GBP 10,256,571; 2017 GBP 13,104,244; 2018 GBP 14,858,364 (restated to GBP 15,063,364 in the following year's accounts); 2019 GBP 15,811,299; 2020 GBP 13,488,245; 2021 GBP 16,013,686; 2022 GBP 15,721,045; 2023 GBP 17,190,310; 2024 GBP 19,269,344; 2025 GBP 21,504,318 (official statutory filings; values extracted from the iXBRL documents on 14 Dec 2026) — [Companies House filing history](https://find-and-update.company-information.service.gov.uk/company/07928565/filing-history)
- At 31 March 2025 the company held GBP 9,960,609 cash at bank plus GBP 9,868,492 of fixed-asset investments; at 31 March 2019 cash at bank was GBP 15,514,232 — [Companies House filing history](https://find-and-update.company-information.service.gov.uk/company/07928565/filing-history)
- COVID period: Plague Inc. earned an estimated $6-7M "in a matter of months" for a studio of 10 people; sales peaked in March-April 2020; Vaughan: the China spike gave "a year's worth of revenue ... and then it went to nothing" after the removal; Ndemic donated $250k and gave away The Cure free for two years ("We left God knows how many millions on the table") — [mobilegamer.biz, 29 Apr 2025](https://mobilegamer.biz/what-happens-to-a-game-about-pandemics-when-theres-an-actual-pandemic/)
- AppTweak (third-party estimate, US only, 30 days to 5 Feb 2020): US revenue ~$507k on the App Store and ~$226k on Google Play; Google Play downloads went from 8k to 114k and App Store from 2.3k to 4.5k over the period — [AppTweak](https://www.apptweak.com/en/aso-blog/plague-inc-downloads-soar-amid-coronavirus)
- Omdia citing Priori Data (third-party, early 2020): +123% global downloads and +207.1% net revenue year-to-date versus the same period a year earlier — [Omdia](https://omdia.tech.informa.com/om006283/plague-inc-the-mostdownloaded-premium-app-in-italy-and-usa-amidst-coronavirus-outbreak)
- Sensor Tower via Reuters: Plague Inc. generated 78,000 downloads in January 2020 (the report concerns China; the geography of the figure is not explicit in the snippet) — [The Star / Reuters, 4 Feb 2020](https://www.thestar.com.my/tech/tech-news/2020/02/04/millions-in-china-banish-virus-blues-with-online-games-video-apps)

**Spikes and the China removal**

- Both the 2014 Ebola outbreak and the 2020 COVID-19 outbreak caused large surges in new users (no download numbers given for Ebola) — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- January 2020: became the top-selling app in China (BBC, 23 Jan 2020); on 4 Feb 2020 it was the top paid iOS app in the US, ahead of Minecraft — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.)
- 27 Feb 2020: removed from the China App Store; the Cyberspace Administration of China cited "illegal content" without further explanation; Vaughan says iOS and Steam removals in China happened simultaneously — [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.); [mobilegamer.biz](https://mobilegamer.biz/what-happens-to-a-game-about-pandemics-when-theres-an-actual-pandemic/)
- Official player claims moved from 130M (Jun 2020) to 160M (May 2021), then 180M (May 2022) and 190M (Jan 2025) — [PocketGamer.biz](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/); [Wikipedia](https://en.wikipedia.org/wiki/Plague_Inc.); [Game Developer](https://www.gamedeveloper.com/press-release/plague-inc-is-10-years-old); [Ndemic](https://www.ndemiccreations.com/en/news/223-ndemic-creations-2024-2025-report-card-after-inc-is-out)

**First-mover / timing evidence**

- The concept was not original: Vaughan cites the 2008 Flash game Pandemic 2 as a key inspiration and some critics view Plague Inc. as a clone; his own explanation for the success is that it filled an under-developed niche of intelligent, realistic strategy games on mobile, which let it spread organically — [PocketGamer.biz, 12 Mar 2013](https://www.pocketgamer.biz/feature/49231/plague-vs-pandemic-how-james-vaughans-ios-hit-plague-inc-took-the-market-from-its-inspiration/)
- Vaughan in 2020: "luck plays a huge part in its continuing success"; other drivers he lists are regular content updates, localisation, the PC port, platform diversification, customer support and custom scenarios — [PocketGamer.biz, 18 Jun 2020](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- Later clones on the same idea reached roughly a tenth of the scale: Bio Inc (DryGin, 2014) has 13,706,419 Google Play installs versus Plague Inc.'s 135,646,636; Infection Bio War (iOS, released 16 Feb 2014, now Wildlife Studios) has 20,045 US ratings versus 168,716 — [Google Play: Bio Inc](https://play.google.com/store/apps/details?id=air.com.dryginstudios.bioinc&hl=en&gl=US); [Google Play: Plague Inc.](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US); [iTunes Search API](https://itunes.apple.com/search?term=Plague+Inc.&entity=software&country=us)

### Inferences
- Players are not purchasers. Google Play's free version shows ~135.6M installs against ~190M claimed players (~71%, own calculation: 135.6/190; installs are not unique players, so this is indicative only), so the famous player totals say little about paid demand; the paid base is iOS, Steam (VGI: ~4.9M units; SteamSpy: 2-5M owners) and consoles (VGI: ~0.67M units).
- Growth has largely plateaued: +30M players in the 11 months from Jun 2020 to May 2021 (COVID), then +20M in the following 12 months, then only +10M between May 2022 and Jan 2025, and the claim is still "over 190 million" in Dec 2026.
- Profitability floor: GBP 21.5M retained in the company after ~13 years, with 6-14 staff, means cumulative post-tax profit of at least that amount (dividends paid out and any profits routed elsewhere are not visible). Roughly half of it (GBP 10.3M) had already accumulated by March 2016, i.e. within four years of launch; since 2022 reserves have grown by about GBP 1.5-2.2M per year (own calculation from the reserve series: +1.47M FY2023, +2.08M FY2024, +2.23M FY2025). Reserves fell in FY2020 (-2.32M) and FY2022 (-0.29M), which implies distributions larger than that year's profit, so reserves understate lifetime profit.
- Very rough lifetime gross for the whole franchise: if iOS, Android and Steam each contributed "broadly similar" revenue and Steam's lifetime gross is $18M-$45M (own review-multiple estimate vs VGI), total gross across the three is on the order of $50M-$135M (own calculation: 3 x Steam; the "broadly similar" statement is from 2020 and may not hold over the full lifetime). Treat as an order-of-magnitude indication only.
- Timing/first-mover share of the success is large but not quantifiable. Evidence for it: (a) a sub-$5k game reached #1 paid in the US in six days with zero marketing, which was possible on the 2012 paid App Store chart; (b) the idea already existed (Pandemic 2, 2008) but had no strong mobile incarnation; (c) two real-world outbreaks (2014, 2020) produced free global publicity; (d) the 2014 clones built on the same loop reached ~10% of the scale; (e) the founder's own "luck" statement. Evidence against pure luck: 13 consecutive years in the top paid charts and 94% positive on Steam point to sustained quality and live operations.
- Relevance to a "Plague Inc. for zombies": Plague Inc. itself already carries the "Zombies" tag on Steam (667 tag votes) through its zombie-style plague type, so the incumbent already occupies part of the exact niche.

### Gaps
- No official lifetime revenue or turnover for Plague Inc.; UK small-company accounts omit the profit and loss account. Dividends and corporation tax are not visible, and a related entity "NDEMIC LLP" (OC382735) exists at Companies House whose accounts I did not review, so the reserve series is a floor, not a total.
- Accounts for FY2013-FY2016 could not be retrieved (rate-limited / not iXBRL), so the early build-up of profit (2012-2015) is only visible through the March 2016 balance.
- No Sensor Tower, AppMagic or data.ai lifetime mobile revenue estimate for Plague Inc. was found in public sources; their dashboards are paywalled.
- No quantified download figures for the 2014 Ebola spike were found.
- The "45 million infected" 2014 figure and the Sensor Tower "78,000 downloads in January 2020" figure are ambiguous in scope (cumulative vs annual; China vs global).
- Exact development time and the precise platform split of the 2M+ Evolved copies (2018) are not published.

## 2. Ndemic's follow-ups: Rebel Inc. (2018), Rebel Inc: Escalation, After Inc. (2024) and After Inc: Revival — does lightning strike twice?

### Takeaway
With the same founder, the same "Inc." formula and direct cross-promotion to a 190M-player base, Ndemic's follow-ups reached only about 3-25% of Plague Inc.'s scale depending on the metric (Rebel Inc. roughly 11% on Google Play installs and Steam reviews; After Inc. roughly 3%), and on Steam they sit in the ~$1.5M-$2.3M estimated lifetime gross band rather than Plague Inc: Evolved's ~$18M-$45M. They are solid, profitable niche hits by indie standards, but they show that even the originator cannot repeat the original's outcome.

### Cited Findings

**Rebel Inc. (mobile, 2018) and Rebel Inc: Escalation (Steam)**

- Google Play: 14,640,377 installs (badge "10M+"), free to download, rating 4.6, ~478K reviews (retrieved 14 Dec 2026) — [Google Play](https://play.google.com/store/apps/details?id=com.ndemiccreations.rebelinc&hl=en&gl=US)
- iOS (US): $1.99, 41,764 US ratings, average 4.79, released 5 Dec 2018 — [iTunes Search API](https://itunes.apple.com/search?term=Rebel+Inc.&entity=software&country=us)
- Plague Inc. was used to drive "millions of players" to Rebel Inc. at launch (cross-promotion) — [PocketGamer.biz, 18 Jun 2020](https://www.pocketgamer.biz/interview/73676/live-and-kicking-plague-inc-ndemic-creations/)
- Rebel Inc: Escalation on Steam: Early Access 15 Oct 2019, 1.0 on 13 Oct 2021, list price $14.99; 7,091 Steam reviews; publishers now listed as Hooded Horse and Ndemic Creations — [Steam store](https://store.steampowered.com/app/1088790); [VG Insights API](https://vginsights.com/api/v1/game/1088790)
- SteamSpy: 5,849 positive / 1,223 negative (83% positive), owners band 500,000-1,000,000, 98 concurrent users (retrieved 14 Dec 2026) — [SteamSpy](https://steamspy.com/app/1088790)
- VG Insights (third-party estimate): 232,710 units, $2,301,207 gross, 249,050 total wishlists — [VG Insights API](https://vginsights.com/api/v1/game/1088790)
- Own calculation (review multiple): 7,091 x 30 = ~213k units (range 142k-425k); x $14.99 x 0.65 = ~$2.1M gross (range $1.4M-$4.2M) — inputs: [Steam store](https://store.steampowered.com/app/1088790)
- At its 1.0 launch Escalation reached #5 on the Steam best-sellers chart and #1 in Strategy, Simulation and Indie; Ndemic said it was "doing wonderfully" but published no sales figures — [Ndemic, release reflections](https://www.ndemiccreations.com/en/news/167-rebel-inc-escalation-release-reflections)
- Hooded Horse began publishing Rebel Inc: Escalation on PC in 2025 (the deal does not cover the mobile game) — [Ndemic 2025-2026 report card](https://cdn.ndemiccreations.com/en/news/246-ndemic-creations-2025-2026-report-card-after-inc-updates-and-plague-inc-outbreaks); [GamesPress](https://www.gamespress.com/en-US/Rebel-Inc-Escalation-PC-Hooded-Horse)
- Ndemic's Jan 2025 report card says only that Rebel Inc. "continues to do great on the paid charts"; no player total is given in either the 2024-25 or 2025-26 report card — [Ndemic 2024-2025 report card](https://www.ndemiccreations.com/en/news/223-ndemic-creations-2024-2025-report-card-after-inc-is-out)

**After Inc. (mobile, Nov 2024) and After Inc: Revival (Steam)**

- After Inc. launched on iOS and Android in late November 2024 after 3 years of development and debuted at #1 on the charts worldwide, "just like" Plague Inc. and Rebel Inc. — [Ndemic 2024-2025 report card](https://www.ndemiccreations.com/en/news/223-ndemic-creations-2024-2025-report-card-after-inc-is-out)
- It passed 50,000 Google Play downloads within its first three days — [Notebookcheck](https://www.notebookcheck.net/After-Inc-Revival-successor-to-Plague-Inc-conquers-iOS-and-Android.925793.0.html)
- Official, 19 Dec 2025: "3.5 million people have played After Inc."; in the 2025 top-paid mobile charts it ranked #5 in the UK and Germany and #12 in the USA (Plague Inc. ranked higher in every market where both are listed); eight major updates shipped in 2025 — [Ndemic 2025-2026 report card](https://cdn.ndemiccreations.com/en/news/246-ndemic-creations-2025-2026-report-card-after-inc-updates-and-plague-inc-outbreaks)
- Google Play (retrieved 14 Dec 2026): 3,948,384 installs (badge "1M+"), free to download, rating 4.7, ~129K reviews — [Google Play](https://play.google.com/store/apps/details?id=com.ndemiccreations.afterinc&hl=en&gl=US)
- iOS (US): $1.99, 16,940 US ratings, average 4.82, released 26 Nov 2024 — [iTunes Search API](https://itunes.apple.com/search?term=After+Inc.&entity=software&country=us)
- After Inc: Revival on Steam: Early Access 17 Jun 2025, 1.0 on 19 Aug 2026, list price $17.99; 1,754 Steam reviews (retrieved 14 Dec 2026); the store text sells it as from the makers of Plague Inc. "with over 190 million players" — [Steam store](https://store.steampowered.com/app/3337140); [VG Insights API](https://vginsights.com/api/v1/game/3337140)
- VG Insights (third-party estimate): 124,351 units, $1,451,724 gross, 232,529 total wishlists, 1,442 of 1,775 reviews positive (81%) — [VG Insights API](https://vginsights.com/api/v1/game/3337140)
- Own calculation (review multiple): 1,754 x 30 = ~53k units (range 35k-105k); x $17.99 x 0.65 = ~$0.62M gross (range $0.41M-$1.23M). VGI's figure implies 71 units per Steam review, which is high for a 2025 release, so VGI may be on the generous side — inputs: [Steam store](https://store.steampowered.com/app/3337140)
- The Revival demo was among the most-played demos in Steam's June 2025 Next Fest and had 2,688 demo reviews; Ndemic has published no sales figures for Revival — [Ndemic 2025-2026 report card](https://cdn.ndemiccreations.com/en/news/246-ndemic-creations-2025-2026-report-card-after-inc-updates-and-plague-inc-outbreaks); [Steam demo page](https://store.steampowered.com/app/3676860)
- Revival left Early Access (press release) — [GamesPress](https://www.gamespress.com/After-Inc-Revival-leaves-Early-Access)

**Relative scale versus Plague Inc. (own calculations on the snapshots above, 14 Dec 2026)**

| Metric | Plague Inc. | Rebel Inc. | After Inc. | Rebel / Plague | After / Plague |
|---|---|---|---|---|---|
| Google Play installs | 135,646,636 | 14,640,377 | 3,948,384 | 10.8% | 2.9% |
| iOS US rating count | 168,716 | 41,764 | 16,940 | 24.8% | 10.0% |
| Steam reviews (Evolved / Escalation / Revival) | 60,790 | 7,091 | 1,754 | 11.7% | 2.9% |
| VGI Steam gross (third-party est.) | $45.09M | $2.30M | $1.45M | 5.1% | 3.2% |

Sources for the table: [Google Play: Plague Inc.](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US), [Rebel Inc.](https://play.google.com/store/apps/details?id=com.ndemiccreations.rebelinc&hl=en&gl=US), [After Inc.](https://play.google.com/store/apps/details?id=com.ndemiccreations.afterinc&hl=en&gl=US); [iTunes Search API](https://itunes.apple.com/search?term=Rebel+Inc.&entity=software&country=us); Steam store pages for [246620](https://store.steampowered.com/app/246620), [1088790](https://store.steampowered.com/app/1088790), [3337140](https://store.steampowered.com/app/3337140); VG Insights API for [246620](https://vginsights.com/api/v1/game/246620), [1088790](https://vginsights.com/api/v1/game/1088790), [3337140](https://vginsights.com/api/v1/game/3337140).

### Inferences
- Lightning did not strike twice even for the originator. With the best possible starting position (brand, #1 paid-chart debuts, cross-promotion to the Plague Inc. audience, 11-14 staff, three years of development for After Inc.), the follow-ups landed at roughly one tenth (Rebel Inc.) and one thirtieth (After Inc.) of Plague Inc. on like-for-like volume metrics. After Inc. is younger (two years vs eight for Rebel Inc.), so part of the gap is age, but its 13-month official total of 3.5M players compares with Plague Inc.'s tens of millions in its early years.
- The follow-ups are still good businesses: an estimated ~$1.5M-$2.3M Steam gross each plus paid-iOS and free-Android income, and the company's retained earnings kept rising by ~GBP 2M per year in FY2024-FY2025 (which includes the After Inc. mobile launch in the FY to March 2025).
- For an unknown studio without a 190M-player cross-promotion channel, Ndemic's follow-ups are better read as an upper-range ("high scenario") reference than as a median.
- After Inc. is thematically the closest Ndemic title to a zombie game (it is marketed as the post-apocalyptic successor to Plague Inc.), and it is the weakest of the three commercially so far; this is a caution against assuming the zombie/post-apocalypse wrapper by itself lifts the formula.

### Gaps
- No official sales or revenue figures exist for Rebel Inc., Rebel Inc: Escalation, After Inc. or After Inc: Revival; only the 3.5M "people have played" figure for After Inc. (Dec 2025).
- No official cumulative player count for Rebel Inc. was found in Ndemic's recent posts.
- SteamSpy has no usable owner band for After Inc: Revival (shows the default 0-20,000 with zero reviews recorded), so there is only one third-party unit estimate (VGI).
- iOS rating counts are US-store only and are a weak proxy for paid downloads; no paid-download estimates were found.

## 3. Direct and adjacent comparables on Steam: review counts, estimated owners/revenue, price, release date, team

### Takeaway
On Steam, pandemic/zombie strategy-sim comparables fall into four clear tiers of estimated lifetime gross: flops under ~$0.25M (Undead Inc., Quarantine 2017, Zombie Cure Lab, digital Pandemic), a "respectable niche" tier of ~$0.3M-$0.6M (both Infectonator titles), a "niche hit" tier of ~$1.5M-$2.5M (Zombie Night Terror, Bio Inc. Redemption, Rebuild 3, Atom Zombie Smasher, Rebel Inc: Escalation, After Inc: Revival) and breakouts of $15M+ (Infection Free Zone, Quarantine Zone: The Last Check, They Are Billions, Plague Inc: Evolved), with Project Zomboid (~$190M-$210M) as the ceiling. Notably, the zombie titles in which the player spreads the infection (Infectonator 3, Zombie Night Terror) top out around $0.5M-$2.2M, while, apart from Plague Inc: Evolved itself, every $8M+ breakout in the sample casts the player as the human defender.

### Cited Findings

**Method notes**

- SteamSpy owner bands and positive/negative review counts: SteamSpy public API, retrieved 14 Dec 2026 (third-party estimate; bands include free/bundled copies) — [SteamSpy API example](https://steamspy.com/api.php?request=appdetails&appid=246620)
- VG Insights units and revenue: public VGI game endpoint, fields `units_sold_vgi` and `revenue_vgi`, retrieved 14 Dec 2026 (third-party model; gross) — [VG Insights API example](https://vginsights.com/api/v1/game/246620)
- Review-multiple estimate (own calculation): units = Steam reviews x 30 (range x20 to x60); gross = units x current US list price x 0.65. Basis for the multiplier: the average sales-per-review ratio fell from 93 in 2013 to 32 in 2023 (GameDiscoverCo & Gamalytic), GameDiscoverCo's guidance range for new launches is 20-60, and medians by launch year were 74 (pre-2017), 51 (2019) and 38 (2020) (GameDiscoverCo survey figures, via search summary) — [GameDev Reports: GameDiscoverCo & Gamalytic](https://gamedevreports.substack.com/p/gamediscoverco-and-gamalytic-insights); [GameDiscoverCo](https://newsletter.gamediscover.co/p/what-steam-review-count-tells-us)
- The 0.65 price-realisation factor is my assumption, calibrated on VGI's own numbers: VGI gross divided by VGI units equals 57%-72% of list price for the larger titles below (e.g. Plague Inc: Evolved $9.20 of $14.99 = 61%; Infection Free Zone $17.48 of $24.99 = 70%; Quarantine Zone $14.41 of $19.99 = 72%; Project Zomboid $14.37 of $24.99 = 57%) — [VG Insights API example](https://vginsights.com/api/v1/game/1465460)
- For pre-2019 releases the x30 multiple understates units (higher historic sales-per-review ratios), so for older titles the true figure is more likely between my estimate and VGI's.
- Chris Zukowski's rule of thumb: about 1,000 reviews "typically correlates with revenue of $150,000+" — [How To Market A Game, 27 Jan 2026](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/)

**Comparables table (all figures retrieved 14 Dec 2026; revenue = lifetime gross on Steam, third-party or own estimate)**

| Game (developer / publisher) | Steam release (EA -> 1.0) | US list price | Steam reviews (% positive) | SteamSpy owners band | VGI units / gross (third-party) | Own review-multiple estimate: units; gross (range) | Sources |
|---|---|---|---|---|---|---|---|
| Plague Inc: Evolved (Ndemic) | EA 20 Feb 2014 -> 18 Feb 2016 | $14.99 | 60,790 (94%) | 2M-5M | 4,900,336 / $45.09M | 1.82M; $17.8M ($11.9M-$35.5M) | [Steam](https://store.steampowered.com/app/246620), [SteamSpy](https://steamspy.com/app/246620), [VGI](https://vginsights.com/api/v1/game/246620) |
| Rebel Inc: Escalation (Ndemic / Hooded Horse) | EA 15 Oct 2019 -> 13 Oct 2021 | $14.99 | 7,091 (83%) | 500k-1M | 232,710 / $2.30M | 213k; $2.07M ($1.38M-$4.15M) | [Steam](https://store.steampowered.com/app/1088790), [SteamSpy](https://steamspy.com/app/1088790), [VGI](https://vginsights.com/api/v1/game/1088790) |
| After Inc: Revival (Ndemic) | EA 17 Jun 2025 -> 19 Aug 2026 | $17.99 | 1,754 (81%) | no data | 124,351 / $1.45M | 53k; $0.62M ($0.41M-$1.23M) | [Steam](https://store.steampowered.com/app/3337140), [VGI](https://vginsights.com/api/v1/game/3337140) |
| Infectonator 3: Apocalypse (Toge Productions / Armor Games Studios) | 10 May 2018 | $12.99 | 1,290 (84%) | 200k-500k | 50,445 / $0.46M | 39k; $0.33M ($0.22M-$0.65M) | [Steam](https://store.steampowered.com/app/666570), [SteamSpy](https://steamspy.com/app/666570), [VGI](https://vginsights.com/api/v1/game/666570) |
| Infectonator: Survivors (Toge Productions) | EA 4 Apr 2014 -> 8 Aug 2016 | $9.99 | 1,007 (67%) | 50k-100k | 71,237 / $0.52M | 30k; $0.20M ($0.13M-$0.39M) | [Steam](https://store.steampowered.com/app/269310), [SteamSpy](https://steamspy.com/app/269310), [VGI](https://vginsights.com/api/v1/game/269310) |
| Zombie Night Terror (NoClip) | 20 Jul 2016 | $12.99 | 3,404 (93%) | 200k-500k | 281,039 / $2.20M | 102k; $0.86M ($0.57M-$1.72M) | [Steam](https://store.steampowered.com/app/416680), [SteamSpy](https://steamspy.com/app/416680), [VGI](https://vginsights.com/api/v1/game/416680) |
| Undead Inc. (Rightsized Games / Team17) | 2 May 2024 | $19.99 | 159 (35%) | 0-20k | 3,749 / $0.047M | 4.8k; $0.06M ($0.04M-$0.12M) | [Steam](https://store.steampowered.com/app/2104880), [SteamSpy](https://steamspy.com/app/2104880), [VGI](https://vginsights.com/api/v1/game/2104880) |
| Zombie Cure Lab (Thera Bytes / Aerosoft) | EA 7 Dec 2022 -> 27 May 2025 | $24.99 | 395 (71%) | 20k-50k | 14,100 / $0.24M | 12k; $0.19M ($0.13M-$0.38M) | [Steam](https://store.steampowered.com/app/1620290), [SteamSpy](https://steamspy.com/app/1620290), [VGI](https://vginsights.com/api/v1/game/1620290) |
| Bio Inc. Redemption (DryGin Studios) | EA 18 May 2017 -> 8 Mar 2018 | $12.99 | 3,169 (87%) | 200k-500k | 296,597 / $2.43M | 95k; $0.80M ($0.54M-$1.61M) | [Steam](https://store.steampowered.com/app/612470), [SteamSpy](https://steamspy.com/app/612470), [VGI](https://vginsights.com/api/v1/game/612470) |
| Pandemic: The Board Game (Asmodee Digital / Z-Man) | 24 Aug 2018; no longer purchasable (no price returned) | n/a | 414 (61%) | 100k-200k | 13,339 / $0.086M | 12k; n/a | [Steam](https://store.steampowered.com/app/622440), [SteamSpy](https://steamspy.com/app/622440), [VGI](https://vginsights.com/api/v1/game/622440) |
| Quarantine (Sproing / 505 Games) | 24 May 2017 | $9.99 | 326 (60%) | 20k-50k | 21,078 / $0.17M | 9.8k; $0.06M ($0.04M-$0.13M) | [SteamSpy](https://steamspy.com/app/489370), [VGI](https://vginsights.com/api/v1/game/489370) |
| Atom Zombie Smasher (Blendo Games) | 14 Mar 2011 | $9.99 | 1,126 (90%) | 100k-200k | 362,114 / $2.34M | 34k; $0.22M ($0.15M-$0.44M) | [Steam](https://store.steampowered.com/app/55040), [SteamSpy](https://steamspy.com/app/55040), [VGI](https://vginsights.com/api/v1/game/55040) |
| Rebuild 3: Gangs of Deadsville (Northway Games / Sarah Northway) | EA 16 May 2014 -> 29 May 2015 | $14.99 | 1,493 (86%) | 200k-500k | 159,990 / $1.68M | 45k; $0.44M ($0.29M-$0.87M) | [Steam](https://store.steampowered.com/app/257170), [SteamSpy](https://steamspy.com/app/257170), [VGI](https://vginsights.com/api/v1/game/257170) |
| Infection Free Zone (Jutsu Games / Games Operators) | EA 11 Apr 2024 (no 1.0 date recorded) | $24.99 | 17,110 (81%) | 500k-1M | 867,497 / $15.16M | 513k; $8.34M ($5.56M-$16.68M) | [Steam](https://store.steampowered.com/app/1465460), [SteamSpy](https://steamspy.com/app/1465460), [VGI](https://vginsights.com/api/v1/game/1465460) |
| Quarantine Zone: The Last Check (Brigada Games / Devolver Digital) | 12 Jan 2026 | $19.99 | 13,878 (83%) | no data | 1,081,833 / $15.58M | 416k; $5.41M ($3.61M-$10.82M) | [Steam](https://store.steampowered.com/app/3419520), [VGI](https://vginsights.com/api/v1/game/3419520) |
| They Are Billions (Numantian Games) | EA 12 Dec 2017 -> 18 Jun 2019 | $29.99 | 46,541 (85%) | 2M-5M | 984,680 / $20.09M | 1.40M; $27.2M ($18.1M-$54.4M) | [Steam](https://store.steampowered.com/app/644930), [SteamSpy](https://steamspy.com/app/644930), [VGI](https://vginsights.com/api/v1/game/644930) |
| Project Zomboid (The Indie Stone) - ceiling reference | 8 Nov 2013 (Early Access) | $24.99 | 383,055 (94%) | 10M-20M | 14,671,952 / $210.87M | 11.5M; $186.7M ($124M-$373M) | [Steam](https://store.steampowered.com/app/108600), [SteamSpy](https://steamspy.com/app/108600), [VGI](https://vginsights.com/api/v1/game/108600) |
| Yet Another Zombie Survivors (Awesome Games Studio) | EA 13 Jul 2023 -> 20 Aug 2026 | $14.99 | 15,969 (92%) | 500k-1M | VGI record broken (450 units / $5,395) | 479k; $4.67M ($3.11M-$9.34M) | [Steam](https://store.steampowered.com/app/2163330), [SteamSpy](https://steamspy.com/app/2163330), [VGI](https://vginsights.com/api/v1/game/2163330) |

Additional small titles checked for the low end (VGI third-party estimates, 14 Dec 2026): Plague M.D. (2020, $5.99): 161 reviews, 4,830 units, $20,053 gross; Zombie City Defense 2 (2016, $9.99): 208 reviews, 19,674 units, $144,259 gross — [VGI: Plague M.D.](https://vginsights.com/api/v1/game/1423780); [VGI: Zombie City Defense 2](https://vginsights.com/api/v1/game/473970)

**Official or well-sourced sales data points for individual comparables**

- Infection Free Zone (official, publisher report of 14-15 Apr 2024): 154.5 thousand copies on Steam in the first 72 hours and 175.3 thousand including other platforms; revenue including publisher advances PLN 9,595 thousand; production and marketing costs did not exceed PLN 3,420 thousand; launch price $22.49; peak 19,380 concurrent players; ~67% positive from 3,500+ reviews at that point — [Biznesradar, 15 Apr 2024](https://www.biznesradar.pl/a/125214,infection-free-zone-w-72h-od-premiery-znalazla-175-3-tys-nabywcow)
- Infection Free Zone, other trackers: GameSensor shows ~500K copies sold on Steam (third-party), versus VGI's 867K and SteamSpy's 500k-1M band; VGI estimates 1,077,399 total wishlists — [GameSensor](https://gamesensor.info/app/1465460); [VG Insights API](https://vginsights.com/api/v1/game/1465460)
- Quarantine Zone: The Last Check (official): 155,000 copies on day one, 300,000 in three days, 500,000 in a week (Brigada Games); 750,000 by 2 Feb 2026; over 1 million within three months per Devolver Digital's annual report; revenue not disclosed — [WN Hub](https://wnhub.io/news/finance/item-49868); [App2Top](https://app2top.com/news/over-a-million-copies-of-quarantine-zone-the-last-check-have-been-sold-in-three-months-289337.html)
- Quarantine Zone, third-party revenue estimates range from $11.5M gross (962.9K copies, "medium confidence") to $19.9M (997,317 copies at $20); VGI attributes 79% of tracked copies to Steam and 21% to the Microsoft Store (which may include PC Game Pass copies) and estimates 1,143,350 wishlists — [raijin.gg](https://raijin.gg/app/3419520/Quarantine_Zone_The_Last_Check); [DataHumble](https://datahumble.com/quarantine-zone-the-last-check-3419520); [App2Top](https://app2top.com/news/over-a-million-copies-of-quarantine-zone-the-last-check-have-been-sold-in-three-months-289337.html); [VG Insights API](https://vginsights.com/api/v1/game/3419520)
- They Are Billions: reported at beyond 400,000 copies shortly after its 13 Dec 2017 Early Access launch and more than 750,000 copies in a later (undated) GamesBeat feature; no dated official lifetime figure found — [Christian Post](https://www.christianpost.com/news/they-are-billions-early-access-review-roundup.html); [GamesBeat](https://gamesbeat.com/the-making-of-early-access-hit-they-are-billions/)
- Project Zomboid: GameDiscoverCo estimates more than 15 million Steam units (9 Jun 2026; third-party); current price cited as $20; the 2022 online co-op launch produced a 23x sales spike; Build 42 stable released 29 Jul 2026 with a first-ever six-figure concurrent peak of 105,786 — [GameDiscoverCo, 9 Jun 2026](https://newsletter.gamediscover.co/p/how-project-zomboid-just-kept-selling); [PCGamesN](https://www.pcgamesn.com/project-zomboid/build-42-player-count)
- Atom Zombie Smasher and Infectonator 3 on another tracker (third-party, seen via search snippets): ~27.4K copies / $232.3K gross and ~30.5K copies / $237.7K gross respectively, i.e. close to my review-multiple estimates and far below VGI for Atom Zombie Smasher — [raijin.gg: Atom Zombie Smasher](https://raijin.gg/app/55040/Atom_Zombie_Smasher); [raijin.gg: Infectonator 3](https://raijin.gg/app/666570/Infectonator_3_Apocalypse)
- Bio Inc. Redemption on another tracker (third-party, via search snippet): ~69.1K copies / $538.6K gross on Steam; the original mobile Bio Inc. is described as enjoyed by over 15 million players — [raijin.gg](https://raijin.gg/app/612470/Bio_Inc_Redemption); [App Store listing](https://apps.apple.com/us/app/-/id932497563)
- DryGin has since released Bio Inc. Classic (free, 20 Oct 2026; 43 reviews per VGI) and Bio Inc. Total Defense ($9.99, 27 Nov 2026) on Steam — [Steam: Bio Inc. Classic](https://store.steampowered.com/app/5164130); [Steam: Bio Inc. Total Defense](https://store.steampowered.com/app/5164110)
- Zombie Outbreak Simulator: the only Steam listing under that name is an unreleased ("Coming soon") title by a developer called Potato Puppy (app 5431400); the original Binary Space game exists on iOS as a free app with 1,713 US ratings (4.1 average, released 24 May 2012) — [Steam store](https://store.steampowered.com/app/5431400); [iTunes Search API](https://itunes.apple.com/search?term=Zombie+Night+Terror&entity=software&country=us)
- Mobile versions of PC comparables: Zombie Night Terror is $6.99 on iOS (3,393 US ratings) and $6.99 on Google Play (249,395 installs, rating 3.8); Rebuild 3 is $4.99 on Google Play (298,658 installs, rating 4.5); Infectonator 3 is $4.99 on iOS (1,791 US ratings). Google Play install counts for paid apps include Play Pass and promotional free periods, so they are not paid unit sales — [Google Play: Zombie Night Terror](https://play.google.com/store/apps/details?id=com.pid.znt&hl=en&gl=US); [Google Play: Rebuild 3](https://play.google.com/store/apps/details?id=air.com.sarahnorthway.rebuild3&hl=en&gl=US); [iTunes Search API](https://itunes.apple.com/search?term=Infectonator&entity=software&country=us)
- VGI total-wishlist estimates give a sense of pre-launch interest by tier: Undead Inc. 19,272; Rebuild 3 36,280; Infectonator 3 47,550; Zombie Night Terror 54,588; Zombie Cure Lab 54,781; Bio Inc. Redemption 73,883; After Inc: Revival 232,529; Rebel Inc: Escalation 249,050; Plague Inc: Evolved 498,930; They Are Billions 859,859; Infection Free Zone 1,077,399; Quarantine Zone 1,143,350 (third-party, lifetime totals, not launch-day wishlists) — [VG Insights API example](https://vginsights.com/api/v1/game/2104880)

### Inferences
- Tiering by estimated lifetime Steam gross (taking the span between my review-multiple estimate and VGI): flop <$0.25M (Undead Inc., Plague M.D., Pandemic digital, Quarantine 2017, Zombie City Defense 2, Zombie Cure Lab); respectable niche $0.2M-$0.6M (Infectonator 3, Infectonator: Survivors); niche hit $0.6M-$2.5M (After Inc: Revival, Rebuild 3, Zombie Night Terror, Bio Inc. Redemption, Atom Zombie Smasher, Rebel Inc: Escalation); breakout $8M-$45M (Infection Free Zone, Quarantine Zone, They Are Billions, Plague Inc: Evolved); ceiling ~$190M-$210M (Project Zomboid).
- The median VGI gross across the 16 named comparables (excluding Project Zomboid and the broken Yet Another Zombie Survivors record) is ~$1.9M (own calculation: mean of the 8th and 9th values, $1.68M and $2.20M). This is heavily survivor-biased: these are the games people still remember, not a random sample of the niche.
- Publisher backing does not rescue a weak product: Undead Inc. (Team17) and Quarantine (505 Games) are both at or below ~$0.2M, and both sit at 35-60% positive reviews. Review score is the clearest separator between tiers: every title above ~$1.5M is at 81%+ positive.
- "Play as the outbreak" titles are capped lower than "survive the outbreak" titles in this sample. Player-as-infection games: Infectonator 3 (~$0.3M-$0.5M), Zombie Night Terror (~$0.9M-$2.2M), Plague Inc: Evolved (the outlier). Player-as-human games dominate the $15M+ tier (Infection Free Zone, Quarantine Zone, They Are Billions, Project Zomboid). The sample is small, but it suggests the villain-perspective zombie sim has no proven $5M+ precedent other than Plague Inc. itself.
- Both recent breakouts had a distinctive, streamable hook rather than a familiar formula (Infection Free Zone: play on real-world map data; Quarantine Zone: checkpoint-inspection sim) and each accumulated over a million wishlists on VGI's estimate. Infection Free Zone recouped its roughly PLN 3.4M budget about 2.8x within 72 hours (own calculation: 9,595 / 3,420).
- VGI's unit estimates look too high for some pre-2016 titles (e.g. 322 units per review for Atom Zombie Smasher, probably reflecting bundle-era copies sold for cents) and too low for They Are Billions (21 units per review, against a SteamSpy band of 2-5M). Where VGI and the review-multiple estimate diverge by more than 3x, the report should quote both.

### Gaps
- Team sizes: only Ndemic's is documented (section 1). I did not find sourced head-counts for Toge Productions, NoClip, DryGin, Jutsu Games, Brigada Games, Numantian Games, Rightsized Games or Thera Bytes in this pass.
- No developer-published sales figures were found for Infectonator 3, Infectonator: Survivors, Zombie Night Terror, Undead Inc., Zombie Cure Lab, Bio Inc. Redemption, Atom Zombie Smasher or Rebuild 3 (a targeted search for Sarah Northway's and Brendon Chung's published sales data returned nothing usable).
- Gamalytic's per-game estimates could not be retrieved (API requires a paid key; the site is client-rendered), and SteamDB blocks automated access, so the per-game third-party estimates rest mainly on VGI plus scattered raijin.gg / GameSensor / DataHumble values.
- Bio Inc. Nemesis: no listing found on Steam, the US App Store search or Google Play search; no data.
- Pandemic: The Board Game (digital): SteamSpy's 100k-200k owners conflicts with VGI's 13,339 units; the delisting date and Asmodee's sales were not verified. VGI's 921,092 "Xbox units" most likely reflect subscription access rather than sales.
- Yet Another Zombie Survivors: VGI's record is evidently corrupted after the 1.0 re-listing; only SteamSpy's band and my review-multiple estimate are available.
- They Are Billions and Project Zomboid: no dated official lifetime sales statement found; third-party estimates for Zomboid range from 9M to over 20M copies.

## 4. Mobile clones of Plague Inc. and zombie infection simulators on Google Play and iOS: downloads, ratings, and whether they earn meaningful money

### Takeaway
Only one Plague Inc.-style clone ever reached eight-figure installs (Bio Inc, 13.7M on Google Play, roughly 10% of Plague Inc.); the next tier of infection/zombie-outbreak simulators sits at roughly 0.5M-5M free installs, and paid entries in the niche are commercially negligible (a few hundred to ~10,000 installs). I found no public revenue estimates for any clone, so whether they earn meaningful money cannot be confirmed; the install counts imply modest ad/IAP income at best for all but Bio Inc.

### Cited Findings

**Google Play snapshot, retrieved 14 Dec 2026 (exact install counters embedded in the store pages; all free to download unless a price is shown)**

| App (developer) | Installs | Rating | Reviews | Price | Source |
|---|---|---|---|---|---|
| Plague Inc. (Ndemic) | 135,646,636 | 4.7 | 4.07M | free | [Google Play](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US) |
| Rebel Inc. (Ndemic) | 14,640,377 | 4.6 | 478K | free | [Google Play](https://play.google.com/store/apps/details?id=com.ndemiccreations.rebelinc&hl=en&gl=US) |
| Bio Inc Plague Doctor Offline (DryGin Studios) | 13,706,419 | 4.5 | 423K | free | [Google Play](https://play.google.com/store/apps/details?id=air.com.dryginstudios.bioinc&hl=en&gl=US) |
| Infectonator (Armor Games Studios) | 4,981,677 | 4.5 | 153K | free | [Google Play](https://play.google.com/store/apps/details?id=air.com.armorgames.infectonator&hl=en&gl=US) |
| Zombie Hive (Springcomes) | 4,028,704 | 4.2 | 41.5K | free | [Google Play](https://play.google.com/store/apps/details?id=com.spcomes.zombiehive&hl=en&gl=US) |
| After Inc. (Ndemic) | 3,948,384 | 4.7 | 129K | free | [Google Play](https://play.google.com/store/apps/details?id=com.ndemiccreations.afterinc&hl=en&gl=US) |
| Bio Inc. Redemption : Plague (DryGin Studios) | 2,896,051 | 4.3 | 31K | free | [Google Play](https://play.google.com/store/apps/details?id=com.dryginstudios.bioincredemption&hl=en&gl=US) |
| Biotix: Phage Genesis (Ten Percent Red) | 2,835,432 | 3.3 | 170K | free | [Google Play](https://play.google.com/store/apps/details?id=com.tenpercentred.biotix&hl=en&gl=US) |
| Sandbox Zombies (moss.red) | 2,306,078 | 4.3 | 21.2K | free | [Google Play](https://play.google.com/store/apps/details?id=com.bengilchrist.sandboxzombies&hl=en&gl=US) |
| Earth Destruction Simulator (DobroGames; package name "outbreak.infection") | 2,112,274 | 3.8 | 6.94K | free | [Google Play](https://play.google.com/store/apps/details?id=com.dobrogames.outbreak.infection&hl=en&gl=US) |
| Patient Zero: Virus Simulator (Brightika) | 1,973,011 | 4.1 | 21.4K | free | [Google Play](https://play.google.com/store/apps/details?id=com.gg.patient&hl=en&gl=US) |
| XCore Galactic Plague Strategy (Kaiser Studio) | 1,240,457 | 3.9 | 12.4K | free | [Google Play](https://play.google.com/store/apps/details?id=com.stanko.thealliance&hl=en&gl=US) |
| Idle Infection (Casual Azur Games) | 1,070,385 | 4.0 | 5.82K | free | [Google Play](https://play.google.com/store/apps/details?id=evil.plague.virus&hl=en&gl=US) |
| Virox: Global Outbreak (LeyiGames) | 601,014 | 4.5 | 16.7K | free | [Google Play](https://play.google.com/store/apps/details?id=leyi.frozenislandpro&hl=en&gl=US) |
| Virus Evolution: Destroy Earth (Kwalee) | 448,197 | 4.0 | 1.85K | free | [Google Play](https://play.google.com/store/apps/details?id=com.OlegVegera.VirusTakeover&hl=en&gl=US) |
| Rebuild (Northway Games) | 346,323 | 4.6 | 19.3K | $2.99 | [Google Play](https://play.google.com/store/apps/details?id=air.com.sarahnorthway.rebuild2&hl=en&gl=US) |
| Rebuild 3: Gangs of Deadsville (Northway Games) | 298,658 | 4.5 | 7.52K | $4.99 | [Google Play](https://play.google.com/store/apps/details?id=air.com.sarahnorthway.rebuild3&hl=en&gl=US) |
| Zombie Night Terror (Plug In Digital) | 249,395 | 3.8 | 1.91K | $6.99 | [Google Play](https://play.google.com/store/apps/details?id=com.pid.znt&hl=en&gl=US) |
| Zombie Simulator Z - Freemium (GorillaGamesStudio) | 245,162 | 3.7 | 3.71K | free | [Google Play](https://play.google.com/store/apps/details?id=com.GorillaGamesStudio.ZombieFree&hl=en&gl=US) |
| Antidote COVID-19 (Psyon Games) | 107,209 | 3.8 | 354 | free | [Google Play](https://play.google.com/store/apps/details?id=com.psyongames.antidote2&hl=en&gl=US) |
| Pandemic (Seadex) | 27,956 | 3.5 | 216 | free | [Google Play](https://play.google.com/store/apps/details?id=de.seadex.games.pandemic&hl=en&gl=US) |
| Zombie Simulator Z (GorillaGamesStudio) | 9,921 | 4.4 | 473 | $4.99 | [Google Play](https://play.google.com/store/apps/details?id=com.GorillaGamesStudio.Zombie&hl=en&gl=US) |
| Infection Simulator (SSTREAM) | 1,181 | n/a | n/a | free | [Google Play](https://play.google.com/store/apps/details?id=com.sstream.infection&hl=en&gl=US) |
| OutbreakGo: Virus Simulator (BananaDoor) | 1,052 | n/a | n/a | free | [Google Play](https://play.google.com/store/apps/details?id=com.bananadoor.outbreakgo&hl=en&gl=US) |
| Town of the Undead: Zombie Sim (S. Kouzounis) | 440 | 4.5 | 21 | $5.29 | [Google Play](https://play.google.com/store/apps/details?id=com.townoftheundead.game&hl=en&gl=US) |
| Protocol Z (GorillaGamesStudio) | 206 | 4.7 | 23 | $7.99 | [Google Play](https://play.google.com/store/apps/details?id=com.protocolz.zombiesim&hl=en&gl=US) |
| Zombie Build: Infection Zone (GSi) | 161 | 3.2 | n/a | free | [Google Play](https://play.google.com/store/apps/details?id=com.bnb.games&hl=en&gl=US) |
| Outbreak Tycoon (AppTube) | 17 | n/a | n/a | free | [Google Play](https://play.google.com/store/apps/details?id=dev.apptube.outbreak_tycoon&hl=en&gl=US) |

**iOS App Store (US store), retrieved 14 Dec 2026 via the iTunes Search API**

- Plague Inc.: $0.99, 168,716 US ratings (4.81) — [iTunes Search API](https://itunes.apple.com/search?term=Plague+Inc.&entity=software&country=us)
- Infection Bio War (Wildlife Studios; released 16 Feb 2014): free, 20,045 US ratings (4.58) — [iTunes Search API](https://itunes.apple.com/search?term=Plague+Inc.&entity=software&country=us)
- Bio Inc. - Biomedical Plague (DryGin; released 19 Nov 2014): free, 2,425 US ratings (4.35); Bio Inc. Redemption (iOS release 7 Dec 2020): free, 2,217 US ratings (4.65) — [iTunes Search API](https://itunes.apple.com/search?term=Bio+Inc&entity=software&country=us)
- Infectonator (2012): free, 1,922 US ratings (4.73); Infectonator 3: Apocalypse (iOS release 30 May 2019): $4.99, 1,791 US ratings (4.8) — [iTunes Search API](https://itunes.apple.com/search?term=Infectonator&entity=software&country=us)
- Zombie Night Terror (iOS release 21 May 2019): $6.99, 3,393 US ratings (4.77); Zombie Outbreak Simulator (Binary Space, 2012): free, 1,713 US ratings (4.1) — [iTunes Search API](https://itunes.apple.com/search?term=Zombie+Night+Terror&entity=software&country=us)

**Revenue evidence**

- No public Sensor Tower / AppMagic / data.ai revenue estimates were found for any clone. The open tracker AppGoblin shows only a coarse "$100K+" monthly revenue band for Plague Inc. on Android and no revenue band for Rebel Inc., After Inc., Bio Inc or the smaller clones (third-party; low reliability; an earlier search snippet showed "$200K+" for the same app and "$10K+" for iOS) — [AppGoblin: Plague Inc. Android](https://appgoblin.info/apps/com.miniclip.plagueinc); [AppGoblin: Plague Inc. iOS](https://appgoblin.info/apps/525818839)
- AppBrain estimates DryGin Studios' apps at about 20 million Android installs in total; AppGoblin lists Bio Inc. Redemption on Android at 2.8M installs and 174.4K monthly active users (third-party) — [AppBrain](https://www.appbrain.com/dev/DryGin+Studios/); [AppGoblin](https://appgoblin.info/apps/com.dryginstudios.bioincredemption)
- Mobile market context: Sensor Tower puts 2025 mobile game IAP revenue at about $82 billion; AppMagic data cited in industry commentary shows just under 750 paid mobile titles launched in 2025 (+77% year on year), with PC/console-to-mobile ports rising from 7 to 23 (via search summary; the exact page carrying the AppMagic figures is uncertain) — [Sensor Tower press release](https://sensortower.com/press/press-release-sensor-tower-state-of-gaming-gaming-drove-52-billion-downloads-82b-iap-revenue-on-mobile-and-12b-premium-revenue-on-steam); [Deconstructor of Fun](https://www.deconstructoroffun.com/blog/seven-things-the-2025-state-of-gaming-report-actually-tells-us)

### Inferences
- Scale ladder on Google Play: the genre leader has 135.6M installs; the best clone (Bio Inc) ~10% of that; a cluster of "successful" infection/zombie sims sits at 0.5M-5M installs (0.4%-3.7% of Plague Inc.); most entrants are below 100k and many below 2,000.
- Paid mobile entries from unknown developers do not sell: Zombie Simulator Z ($4.99) has 9,921 installs, Protocol Z ($7.99) 206, Town of the Undead ($5.29) 440. Even if every install were a full-price purchase, gross would be roughly $49.5k, $1.6k and $2.3k respectively (own calculation: installs x price; an upper bound because installs include promotions).
- Paid ports of well-reviewed PC games reach low hundreds of thousands of installs at best on Android (Zombie Night Terror 249k, Rebuild 3 299k), and those counts include Play Pass and promotional periods, so real paid revenue is likely well under installs x price.
- Even Ndemic's After Inc., with a #1 paid debut and the Plague Inc. cross-promotion, has ~3.9M Google Play installs after two years. For a newcomer, Bio Inc-level installs (which took 12 years to accumulate) are an extreme upside, not a plan.
- Derived, very rough monetisation benchmark (own calculation, chain of estimates): if Android contributed about one third of an estimated $50M-$135M franchise gross (section 1), Plague Inc. earned on the order of $0.12-$0.33 gross per Google Play install over its lifetime ($17M-$45M / 135.6M). Applying this best-in-class ratio to a clone with 0.5M-2M installs gives roughly $60k-$660k lifetime gross; ad-only clones with weaker retention will be well below that. This is an illustration, not a sourced benchmark.
- On this evidence, mobile clones other than Bio Inc probably do not earn "meaningful" money in the sense of sustaining a team, but this cannot be confirmed without paid-tier Sensor Tower / AppMagic data.

### Gaps
- No revenue estimates for any mobile clone (Bio Inc, Infection Bio War, Zombie Hive, Patient Zero, Virox etc.); Sensor Tower, AppMagic and data.ai per-app revenue is paywalled.
- iOS download counts are not public; US rating counts are only a rough popularity proxy and exclude other storefronts (notably China, which was Plague Inc.'s second-largest market).
- Google Play listings for Infection Bio War, Zombie Outbreak Simulator (Binary Space), Infectonator 3 and Pandemic: The Board Game were not found (possibly delisted or under package names I could not resolve), so their Android installs are missing.
- No published benchmark was found for the typical revenue of premium/paid or ad-supported strategy games on mobile (median or percentile); the only context is market totals and the count of paid releases.
- Bio Inc. Nemesis: no data found on any store.

## 5. Typical revenue distribution for indie strategy/simulation games on Steam (2024-2026) and for premium or ad-supported strategy games on mobile

### Takeaway
The typical Steam release earns almost nothing: Gamalytic's estimate for 2025 releases is a median of about $249 gross, with ~66% under $1,000, ~10% at $50k or more and ~8% over $100k; only about 3% of releases reach 1,000 reviews (roughly $150k+ gross), with Simulation (4.1%) and Management (3.4%) somewhat above average and RTS (0.9%) and city builders (0.5%) well below. No comparable published distribution exists for premium or ad-supported mobile strategy games.

### Cited Findings

**Steam-wide distribution (Gamalytic estimates, third-party)**

- Games first released 1 Jan-21 Oct 2025: median gross revenue $249 (2024: $222, the lowest of 2020-2025); average $358,900 (the lowest of 2020-2025); ~40% did not recoup the $100 Steam fee; 66% earned under $1,000; 9.9% earned $50,000 or more — [80.lv, 22 Oct 2025](https://80.lv/articles/analysts-report-drop-in-game-revenue-on-steam-despite-growing-number-of-releases)
- Units sold by the same cohort: 47.5% under 100 copies; 28% 100-1,000; 16% 1,000-10,000; 5.4% 10,000-50,000; 1.2% 50,000-100,000; 1.8% over 100,000 — [80.lv, 22 Oct 2025](https://80.lv/articles/analysts-report-drop-in-game-revenue-on-steam-despite-growing-number-of-releases)
- Same dataset: 15,274 games released in 2025 by 21 Oct (2024 full-year record: 18,604); 8% grossed over $100K; 65.9% under $1,000; bottom 30% averaged $37; top 5% averaged over $300K — [OpenCritic, 21 Oct 2025](https://opencritic.com/news/22399/only-8-of-steam-games-gross-over-100-thousand-40-make-less-than-steam-listing-fees)
- A separate Q1 2026 analysis reports a Steam median of about $290 — [games-stats.com](https://games-stats.com/blog/Steam_in_Q12026/)

**Hit rates by genre (Chris Zukowski, How To Market A Game; based on reaching 1,000 reviews)**

- 2025: 20,282 games released; 608 reached 1,000 reviews (579 of them AA/indie); success rate 2.99% (2024: 2.44% of 18,239; 2023: 2.56% of 13,834; 2022: 2.74% of 12,304) — [How To Market A Game, 27 Jan 2026](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/)
- 2025 share of releases reaching 1,000 reviews by genre: Open World Survival Craft 20.8% (15/72); Farming 8.3%; Roguelike Deckbuilder 5.1%; Simulation 4.1% (43/1,048; 2024: 3.76%); Management 3.4% (19/549; 2024: 5.43%); Horror 3.2% (39/1,208); Idle 2.79%; RTS 0.9% (4/442); City Builder 0.5% (2/397; 2024: 2.70%); Puzzle 0.34% — [How To Market A Game, 27 Jan 2026](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/)
- About 1,000 reviews "typically correlates with revenue of $150,000+"; a well-marketed game can gather roughly 150 reviews through developer effort alone — [How To Market A Game, 27 Jan 2026](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/)
- Older cohort view (2019 releases, VGI data via Zukowski): median lifetime revenue $1,136; 90th percentile about $198,000 (second-hand summary) — [How To Market A Game, 28 Nov 2022](https://howtomarketagame.com/2022/11/28/the-median-indie-game-does-not-earn-a-whole-lot/); [Steam Page Analyzer](https://www.steampageanalyzer.com/blog/indie-game-revenue-data)

**Genre context (GameDiscoverCo, VG Insights, others)**

- Share of all-time Steam revenue among games grossing over $1M: Action 58.37%, RPG 17.11%, Strategy 13.97%, Simulation 9.76%; within Strategy, base building is 7.22% and colony sims 5.58% of genre revenue — [GameDev Reports summarising GameDiscoverCo, 17 Jul 2025](https://gamedevreports.substack.com/p/gamediscoverco-steam-revenue-distribution)
- VG Insights developer segments (Oct 2024 indie report): hobby developers (1-2 people) 2,000-20,000 copies and ~$50k revenue; small teams (3-15 people) 20,000-200,000 copies and ~$1M; middle market (15-50 people) 200,000-1M copies and ~$10M; a studio's second game sells 40% better than its first on average — [GameDev Reports summarising VG Insights, 17 Oct 2024](https://gamedevreports.substack.com/p/video-game-insights-indie-games-on)
- Indie games were 48% of Steam full-game revenue (Jan-Sep 2024) and 58% of copies sold — [GameDev Reports summarising VG Insights](https://gamedevreports.substack.com/p/video-game-insights-indie-games-on)
- Steam Page Analyzer's own (non-measured) estimates of lifetime gross for games with 100+ reviews: colony sim / management $150,000-$400,000; city builder $75,000-$250,000; survival crafting $100,000-$350,000; the site states the ranges are estimates derived from review counts, not measured medians — [Steam Page Analyzer, 3 Mar 2026](https://www.steampageanalyzer.com/blog/steam-revenue-by-genre)

**Sales curve and Early Access benchmarks (GameDiscoverCo)**

- For Steam games released Jul 2023-Jul 2025 that sold at least 1,000 copies in month one: first-year revenue is 2.46x first-week revenue (down from 3.05x in a 2021 survey); by the end of year 1 revenue is 1.67x first-month revenue and by the end of year 2 about 2x — [GameDiscoverCo](https://newsletter.gamediscover.co/p/what-long-tail-should-you-expect); [GameDev Reports](https://gamedevreports.substack.com/p/gamediscoverco-the-long-tail-of-steam)
- In 2025 the median game's revenue in its 1.0 release month was only about 40% of its first Early Access month — [Game World Observer, 10 Dec 2025](https://gameworldobserver.com/2025/12/10/according-to-gamediscoverco-most-games-on-steam-earn-less-after-leaving-early-access-than-they-do-at-launch)
- Sales-per-review ratio: 93 in 2013 falling to 32 in 2023; discounts of 30% or more raise it to 40-57 — [GameDev Reports: GameDiscoverCo & Gamalytic](https://gamedevreports.substack.com/p/gamediscoverco-and-gamalytic-insights)

**Mobile**

- 2025 totals (Sensor Tower): about $82 billion mobile game IAP revenue (+~1% year on year) versus $11.7 billion premium revenue on Steam — [Sensor Tower press release](https://sensortower.com/press/press-release-sensor-tower-state-of-gaming-gaming-drove-52-billion-downloads-82b-iap-revenue-on-mobile-and-12b-premium-revenue-on-steam)
- Just under 750 paid mobile games launched in 2025 (+77% year on year) per AppMagic data (via search summary; source page attribution uncertain) — [Deconstructor of Fun](https://www.deconstructoroffun.com/blog/seven-things-the-2025-state-of-gaming-report-actually-tells-us)

### Inferences
- For planning purposes the "median Steam game" ($249) is not the right comparator for a team that will actually market its game; the relevant question is the probability of clearing known thresholds. Using the 2025 data: roughly 10% of releases clear $50k, 8% clear $100k, and ~3-4% of simulation/management releases reach the ~1,000-review / $150k+ level.
- Genre fit: a "spread the zombie outbreak" map-strategy game is best classed under Simulation/Strategy (Plague Inc: Evolved's own Steam genres). Simulation has an above-average hit rate (4.1%) but map-driven strategy adjacent categories (RTS 0.9%, city builder 0.5% in 2025) are currently far harder; the niche sits between these.
- VGI's small-team benchmark (3-15 people: 20,000-200,000 copies, about $1M) matches the "niche hit" tier in section 3 (Zombie Night Terror, Bio Inc. Redemption, Rebuild 3); the hobby-developer benchmark (2,000-20,000 copies, ~$50k) matches the flop/low tier (Undead Inc., Plague M.D., Quarantine).
- Net-to-developer is materially below gross. One tracker's Plague Inc: Evolved figures imply net of about 62% of gross ($26.9M of $43.6M; own calculation), so a planning haircut of roughly 40% from gross for Valve's cut, VAT and refunds is reasonable before any publisher share.

### Gaps
- No published 2024-2026 median or percentile revenue specifically for the Strategy or Simulation genres on Steam was found (GameDiscoverCo's genre data covers only games above $1M; Zukowski's is hit-rate based; Steam Page Analyzer's ranges are self-described non-measured estimates).
- VG Insights' current percentile chart (median near $5k across 40,000+ games) was only seen second-hand and undated, so it is not quoted as a finding.
- No published revenue distribution for premium/paid or ad-supported strategy games on mobile (Sensor Tower, AppMagic, data.ai publish market totals and top charts, not medians for small titles).
- Gamalytic's own genre-filtered medians could not be retrieved (paid API).

## 6. Realistic low / median / high revenue scenarios for a small-team indie game in this niche

### Takeaway
For a small-team "Plague Inc. for zombies" on Steam, a defensible planning range for lifetime gross is: low/flop under ~$50k (the most likely outcome by base rates), a median for a competently made and marketed entry of roughly $0.2M-$0.6M (Infectonator-level), a high/niche-hit case of ~$1.5M-$2.5M (Zombie Night Terror, Bio Inc. Redemption, Rebel Inc: Escalation level), and a breakout of $15M+ that only titles with a novel hook and a million-plus wishlists have reached. On mobile, a paid release from an unknown developer is negligible (well under ~$50k), a free ad-supported clone that does well reaches 0.5M-2M installs with unknown but probably five- to low-six-figure lifetime revenue, and Plague Inc.'s own outcome should be excluded as a non-repeatable outlier.

### Cited Findings

- Base rates for Steam releases in 2025 (Gamalytic estimates): median $249; ~66% under $1,000; 9.9% at $50k+; 8% over $100K; top 5% average over $300K — [80.lv](https://80.lv/articles/analysts-report-drop-in-game-revenue-on-steam-despite-growing-number-of-releases); [OpenCritic](https://opencritic.com/news/22399/only-8-of-steam-games-gross-over-100-thousand-40-make-less-than-steam-listing-fees)
- Share of 2025 releases reaching 1,000 reviews (~$150k+): 2.99% overall; Simulation 4.1%; Management 3.4%; RTS 0.9%; City Builder 0.5% — [How To Market A Game](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/)
- Flop anchors (VGI third-party gross, 14 Dec 2026): Plague M.D. $20,053; Undead Inc. $46,882 (Team17-published, 35% positive); Pandemic: The Board Game $85,831; Zombie City Defense 2 $144,259; Quarantine (505 Games) $172,186; Zombie Cure Lab $244,925 (2.5 years of Early Access plus 1.0) — [VGI: Plague M.D.](https://vginsights.com/api/v1/game/1423780); [Undead Inc.](https://vginsights.com/api/v1/game/2104880); [Pandemic](https://vginsights.com/api/v1/game/622440); [Zombie City Defense 2](https://vginsights.com/api/v1/game/473970); [Quarantine](https://vginsights.com/api/v1/game/489370); [Zombie Cure Lab](https://vginsights.com/api/v1/game/1620290)
- Median-case anchors: Infectonator 3: Apocalypse $458,860 (VGI) and Infectonator: Survivors $521,290 (VGI), each with roughly 1,000-1,300 Steam reviews — [VGI: Infectonator 3](https://vginsights.com/api/v1/game/666570); [VGI: Infectonator: Survivors](https://vginsights.com/api/v1/game/269310)
- High-case anchors (VGI gross): After Inc: Revival $1,451,724; Rebuild 3 $1,681,011; Zombie Night Terror $2,201,833; Rebel Inc: Escalation $2,301,207; Atom Zombie Smasher $2,335,695; Bio Inc. Redemption $2,426,813 — [VGI: After Inc: Revival](https://vginsights.com/api/v1/game/3337140); [Rebuild 3](https://vginsights.com/api/v1/game/257170); [Zombie Night Terror](https://vginsights.com/api/v1/game/416680); [Rebel Inc: Escalation](https://vginsights.com/api/v1/game/1088790); [Atom Zombie Smasher](https://vginsights.com/api/v1/game/55040); [Bio Inc. Redemption](https://vginsights.com/api/v1/game/612470)
- Breakout anchors: Infection Free Zone $15,163,214 and Quarantine Zone: The Last Check $15,584,511 (VGI gross; Quarantine Zone officially over 1 million copies in three months); They Are Billions $20,085,591; Plague Inc: Evolved $45,085,819 — [VGI: Infection Free Zone](https://vginsights.com/api/v1/game/1465460); [VGI: Quarantine Zone](https://vginsights.com/api/v1/game/3419520); [App2Top](https://app2top.com/news/over-a-million-copies-of-quarantine-zone-the-last-check-have-been-sold-in-three-months-289337.html); [VGI: They Are Billions](https://vginsights.com/api/v1/game/644930); [VGI: Plague Inc: Evolved](https://vginsights.com/api/v1/game/246620)
- Budget reference for a breakout in the adjacent "defend against zombies" sub-genre: Infection Free Zone's production and marketing costs did not exceed PLN 3,420 thousand, against PLN 9,595 thousand of revenue (including advances) in the first 72 hours — [Biznesradar](https://www.biznesradar.pl/a/125214,infection-free-zone-w-72h-od-premiery-znalazla-175-3-tys-nabywcow)
- Mobile anchors (Google Play installs, 14 Dec 2026): paid newcomers 206-9,921 installs (Protocol Z, Town of the Undead, Zombie Simulator Z); successful free clones 0.45M-4.98M (Virus Evolution, Virox, Idle Infection, Patient Zero, Earth Destruction Simulator, Zombie Hive, Infectonator); best clone 13.7M (Bio Inc); After Inc. 3.95M; Plague Inc. 135.6M — [Google Play: Protocol Z](https://play.google.com/store/apps/details?id=com.protocolz.zombiesim&hl=en&gl=US); [Zombie Simulator Z](https://play.google.com/store/apps/details?id=com.GorillaGamesStudio.Zombie&hl=en&gl=US); [Virox](https://play.google.com/store/apps/details?id=leyi.frozenislandpro&hl=en&gl=US); [Infectonator](https://play.google.com/store/apps/details?id=air.com.armorgames.infectonator&hl=en&gl=US); [Bio Inc](https://play.google.com/store/apps/details?id=air.com.dryginstudios.bioinc&hl=en&gl=US); [After Inc.](https://play.google.com/store/apps/details?id=com.ndemiccreations.afterinc&hl=en&gl=US); [Plague Inc.](https://play.google.com/store/apps/details?id=com.miniclip.plagueinc&hl=en&gl=US)
- Long-tail shape: year-1 revenue is about 1.67x first-month revenue and year-2 cumulative about 2x (GameDiscoverCo, 2023-2025 releases) — [GameDev Reports](https://gamedevreports.substack.com/p/gamediscoverco-the-long-tail-of-steam)

### Inferences

**Steam / PC scenarios (lifetime gross over roughly the first 2-3 years, $10-$18 price point; own synthesis of the anchors above)**

| Scenario | Lifetime gross (Steam) | Approx. net to developer (gross x ~0.6, before any publisher share) | Steam reviews it corresponds to | Anchors | Rough likelihood signal |
|---|---|---|---|---|---|
| Flop / low | under $50k (often under $5k) | under $30k | under ~200 | Undead Inc., Plague M.D.; Gamalytic median $249 | Default outcome: ~90% of 2025 releases stayed under $50k |
| Weak but visible | $50k-$250k | $30k-$150k | ~200-700 | Quarantine (2017), Zombie Cure Lab, Zombie City Defense 2 | Inside the top ~10% of releases (9.9% reach $50k+; 8% exceed $100k) |
| Median for a competent, well-marketed entry | $0.2M-$0.6M | $0.12M-$0.36M | ~1,000-1,500 | Infectonator 3, Infectonator: Survivors; Zukowski's 1,000 reviews = $150k+ | Requires being in the top ~3-4% of simulation/management releases |
| High / niche hit | $1.5M-$2.5M | $0.9M-$1.5M | ~3,000-7,000 at 85%+ positive | Zombie Night Terror, Bio Inc. Redemption, Rebel Inc: Escalation, After Inc: Revival, Rebuild 3 | Well inside the ~3% that reach 1,000 reviews (exact share not sourced); the level Ndemic itself reached with its follow-ups |
| Breakout (not plannable) | $8M-$20M+ | $5M-$12M+ | 14,000-47,000 | Infection Free Zone, Quarantine Zone, They Are Billions | Three titles in this sample over nine years; Infection Free Zone and Quarantine Zone each show 1M+ lifetime wishlists on VGI's estimate (They Are Billions ~0.86M) and each had a novel hook |
| Outlier ceiling | $45M (Plague Inc: Evolved) to $210M (Project Zomboid) | n/a | 60,000-380,000 | Plague Inc: Evolved, Project Zomboid | Decade-long live games; exclude from planning |

- The net-to-developer column uses a ~0.6 factor (assumption based on the one tracker ratio in section 5 and the usual 30% platform fee plus VAT and refunds); a publisher deal would reduce it further.
- "Median" here means the median of games that are properly finished and marketed, not the median of all Steam releases. Against the full population, the median outcome is effectively zero revenue.
- Timing: with year-1 revenue about 1.67x month one, a game needs roughly $120k-$360k gross in its launch month to end up in the $0.2M-$0.6M band by the end of year 1 (own calculation: band / 1.67). At an average realised price of about $10 that is roughly 12,000-36,000 copies in month one (own calculation: $120k-$360k / $10). The wishlist total needed to get there depends on conversion rates that were not researched here.

**Mobile scenarios (own synthesis; revenue per install is a derived, low-confidence ratio from section 4)**

| Scenario | Model | Installs / units | Indicative lifetime gross | Anchors |
|---|---|---|---|---|
| Low | Paid ($2-$8) from an unknown developer | 200-10,000 | $1k-$50k (installs x price, upper bound) | Protocol Z, Town of the Undead, Zombie Simulator Z |
| Low | Free, ad-supported | under 100k | probably under $10k-$30k (at $0.12-$0.33 per install) | long tail of sub-100k clones |
| Median for a "successful" clone | Free, ads + IAP | 0.5M-2M | roughly $60k-$660k at Plague-Inc-like monetisation; likely lower for ad-only | Virox, Patient Zero, Earth Destruction Simulator, Idle Infection |
| High | Free Android + paid iOS, strong reviews, years of updates | 4M-14M | roughly $0.5M-$4.5M at the same ratio | Infectonator, Zombie Hive, After Inc., Bio Inc |
| Outlier | First mover, 13 years, two real pandemics | 135M+ Android installs, 190M players | order of $50M-$135M across platforms (very rough) | Plague Inc. |

- The mobile dollar figures are illustrations built on a chain of estimates (VGI Steam gross -> "broadly similar" platform split -> per-install ratio) and should be presented as such; they are not sourced benchmarks.
- Cross-check from the statutory accounts: Ndemic's retained earnings of GBP 21.5M over 190M players is a floor of about GBP 0.11 of retained post-tax profit per player (own calculation), which is consistent in order of magnitude with the per-install range above.

**Overall judgement**

- A hit in this niche for a new small team looks like ~$1.5M-$2.5M lifetime gross on Steam (plus a modest mobile contribution); a median outcome for a well-executed game is a few hundred thousand dollars; a flop is under $50k. Plague Inc.-scale results depend on first-mover timing, a discovery environment that no longer exists (the 2012 paid App Store chart) and exogenous news events, and even Ndemic has not come within a factor of ten of repeating it.
- The recent $15M+ zombie successes came from adjacent designs (defend/inspect as humans) with a fresh mechanic; a straightforward "Plague Inc. with zombies" competes directly with Plague Inc.'s own zombie content at $0.99-$14.99 and with free clones, which argues for planning on the median band unless the design has a comparably novel hook.

### Gaps
- No wishlist-to-sales conversion data was researched here, so the launch-month requirement cannot be translated reliably into a wishlist target.
- Development budgets for the niche-hit tier (Zombie Night Terror, Bio Inc. Redemption, Infectonator 3) are unknown, so return on investment by tier cannot be computed; only Plague Inc. (sub-$5k) and Infection Free Zone (up to PLN 3.42M) have documented budgets.
- Mobile revenue per install for ad-supported strategy/simulation games is not sourced; the scenario table relies on a derived ratio. Paid-tier Sensor Tower / AppMagic data would be needed to firm this up.
- Console revenue (Switch, PlayStation, Xbox) is not included in the scenarios; VGI's console unit estimates for Plague Inc: Evolved (~0.67M) suggest it can add roughly 10-15% on top of Steam units for a mature title, but there is no data for the smaller comparables.
- All third-party Steam estimates carry wide error; where VGI and the review-multiple estimate differ by more than 3x (Plague Inc: Evolved, Atom Zombie Smasher, Rebuild 3, Bio Inc. Redemption, Zombie Night Terror, Quarantine Zone) the tier boundaries above could shift by one band.
