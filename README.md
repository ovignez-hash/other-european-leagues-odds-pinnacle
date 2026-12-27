# ⚽ 44 European Football Leagues Opening & Closing Odds — Pinnacle + 4 Books (free sample)

**Free sample: 44 matches out of 94,510, in the same 142 columns as the full file.**

The full file: 94,510 football matches from 44 European top divisions, from the Eredivisie to the Süper Lig, August 2016 to November 30, 2026. Opening and closing odds of Pinnacle (from September 2018), Bet365 (the whole period), Unibet (from April 2017), Betsson (from July 2022) and Betfair (from November 2023). One row per match: 1X2, Over/Under goals and Asian handicap, plus the half-time markets of Bet365, each price with the time it was recorded (UTC), next to the score.

⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/44-european-football-leagues-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=whop_readme_top)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/aplpqd?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=readme_top) — monthly updates available

🎯 **Only need one league?** The [Eredivisie](https://whop.com/oliviersportsdata/eredivisie-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_eredivisie_top) and the [Süper Lig](https://whop.com/oliviersportsdata/super-lig-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_super_lig_top) are also sold on their own: see [the table below](#one-competition-at-a-time).

---

## What's in this sample

| File | Content |
|---|---|
| `opening_closing_sample/European_Leagues_44_Opening_Closing_Odds_Sample.csv` | 44 matches, 142 columns, UTF-8 with BOM |
| `opening_closing_sample/European_Leagues_44_Opening_Closing_Odds_Sample.xlsx` | The same rows in Excel, typed |

One match per league: the most recent one priced by the most bookmakers.

```python
import pandas as pd
df = pd.read_csv("opening_closing_sample/European_Leagues_44_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
```

## The full file

|  |  |
|---|---|
| Matches | 94,510 |
| Competitions | 44 leagues |
| Prices | 4,204,033, decimal, each with its time (UTC) |
| Columns | 142 |
| Format | One CSV, one Excel workbook per competition, README, list of the fixtures left out |

- Western Europe: Netherlands (Eredivisie), Belgium, Austria, Switzerland, Luxembourg
- British Isles: Scotland (Scottish Premiership), Wales, Northern Ireland, Ireland
- Nordics: Denmark, Sweden, Norway, Finland, Iceland, Faroe Islands
- Central Europe: Poland, Czechia, Slovakia, Hungary, Slovenia
- Balkans, Turkey, Greece and Cyprus: Türkiye (Süper Lig), Greece, Cyprus, Croatia, Serbia, Bosnia & Herzegovina, Montenegro, North Macedonia, Albania, Bulgaria, Romania
- Baltics and Eastern Europe: Estonia, Latvia, Lithuania, Ukraine, Belarus, Moldova, Russia
- Caucasus, Kazakhstan, Israel and Malta: Georgia, Armenia, Azerbaijan, Kazakhstan, Israel, Malta

## One competition at a time

These competitions are also sold on their own: one file for the match odds, another for the corners and cards. Monthly updates are available for each file.

| Competition | Opening & closing odds | Corners & cards odds |
|---|---|---|
| Eredivisie | [Whop](https://whop.com/oliviersportsdata/eredivisie-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_eredivisie_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/ebsiaa?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_eredivisie_gumroad) | [Whop](https://whop.com/oliviersportsdata/eredivisie-corners-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_eredivisie_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/pdrasq?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_eredivisie_gumroad) (corners only) |
| Süper Lig | [Whop](https://whop.com/oliviersportsdata/super-lig-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_super_lig_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/fbyaubo?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=one_super_lig_gumroad) | [Whop](https://whop.com/oliviersportsdata/super-lig-corners-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_super_lig_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/cipwiy?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_super_lig_gumroad) (corners only) |
| Scottish Premiership | – | [Whop](https://whop.com/oliviersportsdata/scottish-premiership-corners-odds/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_scottish_premiership_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/gxpxo?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=corners_scottish_premiership_gumroad) (corners only) |

- **Opening & closing odds**: from the 2020/21 season, Pinnacle, Bet365, 1xBet and Unibet at the opening and at the closing, Betfair Exchange at the closing. 1X2, Over/Under goals and Asian handicap, each price with its time (UTC). Free sample: [25 matches, 18 competitions](https://github.com/ovignez-hash/football-opening-closing-odds-by-league).
- **Corners & cards odds**: from the 2021/22 season, Pinnacle's opening and closing odds with their times, next to the count the bets were settled on. Free sample: [25 matches, 21 competitions](https://github.com/ovignez-hash/football-corners-cards-odds-pinnacle).
- This pack goes further back, to August 2016, and its five books are not exactly the same: Betsson and Betfair Sportsbook instead of 1xBet and Betfair Exchange.

## Coverage, book by book (full file)

Matches with a closing price, and median time of the first and last 1X2 price before kickoff.

| Book | From | 1X2 | Over/Under | Handicap | First price | Last price |
|---|---|---:|---:|---:|---:|---:|
| Pinnacle | Sep 2018 | 67,946 | 68,114 | 28,090 | 42 hours | 5 minutes |
| Bet365 | Aug 2016 | 88,714 | 88,416 | 88,377 | 4 days | 26 minutes |
| Unibet | Apr 2017 | 72,830 | 73,209 | – | 24 hours | 2.8 hours |
| Betfair (Sportsbook) | Nov 2023 | 18,049 | – | – | 5 days | 11 minutes |
| Betsson | Jul 2022 | 33,432 | 28,982 | – | 2 hours | 10 minutes |

## Said plainly

Stated up front rather than discovered after paying.

- Not every bookmaker covers the whole period. Bet365: from August 2016. Unibet: from April 15, 2017. Pinnacle: from September 27, 2018, and from June 23, 2023 for the handicap. Betsson: from July 3, 2022. Betfair: from November 3, 2023.
- Known gaps, with no price or almost none: Pinnacle from August 22 to December 7, 2023; Betfair from October 22, 2024 to September 15, 2025. From late June to August 23, 2026, only Bet365 has prices, without its half-time 1X2.
- The opening is the first price recorded, not always the first one published. Median on the 1X2: Bet365 4 days before kickoff, Pinnacle 42 hours, Betfair 5 days, Unibet 24 hours, Betsson 2 hours.
- One opening and one closing price per market, not every move in between. No live odds.
- Betfair is the Sportsbook, not the Exchange: 1X2 only. Until December 17, 2025 the source recorded two Betfair price lists one after the other: only the main one, with the better prices, is used. Unibet and Betsson: 1X2 and Over/Under, no handicap.
- Russia after March 7, 2022 and Belarus after November 28, 2021: Pinnacle only. Unibet has no price for Moldova and North Macedonia, one match for Albania, none for Montenegro after May 2022. Pinnacle has none for Albania from October 29, 2022 to September 11, 2024.
- Half-time markets: Bet365 only. Over/Under from December 2016 (none from November 2019 to August 2020), 1X2 from January 2018, handicap from August 2020.
- 2,290 matches have no price at all: they stay in the file with their score.
- 18 matches were interrupted and finished on another day, and the feed has no price from before the first kickoff: their odds are left empty. The README lists them.
- Bet365's Over/Under since October 26, 2025: the source often shifted the line by 0.25 goal. 283 openings and closings were corrected against Pinnacle and Betsson; 363 others could not be checked and are kept as published.
- Odds settle on the 90 minutes: extra time is in separate columns.
- The data starts on August 28, 2016, so the seasons under way on that date are incomplete. It runs through November 30, 2026.
- No corners, cards, player props or match statistics here: corners and cards are in [separate files, one per competition](#one-competition-at-a-time).

## One real match

Celtic – Rangers, May 10, 2026, kickoff 11:00 UTC, 3–1. Price of Celtic to win:

| Book | Opening | at (UTC) | Closing | at (UTC) |
|---|---|---|---|---|
| Pinnacle | 2.03 | May 4, 16:46 | 1.862 | May 10, 10:55 |
| Bet365 | 2.15 | May 2, 18:14 | 1.80 | May 10, 10:33 |
| Unibet | 2.02 | May 9, 11:04 | 1.87 | May 10, 10:32 |
| Betfair | 2.15 | May 5, 15:35 | 1.73 | May 10, 10:50 |
| Betsson | 1.85 | May 10, 10:46 | 1.82 | May 10, 10:57 |

## Every price move, live odds, corners, stats: custom files

The other files of this repository show what I hold beyond the opening and the closing: every price move before and during the match, corners, line-ups, events, team and minute-by-minute statistics, bookmaker snapshots, on a few matches. They are not part of the opening & closing file: I deliver them as custom files.

The 5 bookmakers of the file are my own deliberate selection, made to keep it readable: other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the file from the same data, with the same checks.

## In this repository

| Path | What it is |
|---|---|
| `opening_closing_sample/` | The free 44-match sample of the opening & closing file |
| `sample/` | A few matches in the format of my custom files: every price move, live odds, corners, line-ups, events, statistics |
| `OEL_Verify_Before_You_Buy.ipynb` | Notebook on the timestamped data the custom files are cut from (October 2026) |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/Other-European-Leagues-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer.

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**Custom samples are free for everyone: up to 25 matches, from your own list or picked at random by me.** No strings attached: it is your request and your custom file, and the sample is simply what you asked me to build for you. Just curious? Save yourself the wait: the public sample on this page is free too, and ready to download. Larger or multi-season custom extracts are paid services.

A question or a custom sample: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/44-european-football-leagues-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=whop_readme_bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/aplpqd?utm_source=github&utm_medium=repo&utm_campaign=oel_open_close&utm_content=readme_bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
