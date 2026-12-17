# ⚽ Timestamped Football Odds incl. Pinnacle — 44 European Leagues: Eredivisie, Super Lig, Scottish Premiership + 41 More (free sample)

**Free sample: 44 matches out of 92,615, one from each of the 44 leagues.** Same files, same
columns, same formats as the full product. Only the number of matches differs.

Most football odds datasets give you one closing number per match. The full product gives you
**132,116,120 timestamped quotes** from 5 named bookmakers, pre-match and in-play, with the score
and the match clock on the in-play quotes, plus the opening and the closing of every book and market with the
exact time each was recorded, and 4,705,054 dated snapshots from 37 more bookmakers.

⚽ **[→ Get the full dataset on Gumroad](https://sportsdataolivier.gumroad.com/l/aplpqd?utm_source=github&utm_medium=repo&utm_campaign=oel_premium&utm_content=readme_top)** — 92,615 matches, 44 top flights, 482 league-seasons, 2016–2026.

## Custom extracts: your leagues, your bookmakers

The full product shows the full range of what I hold. Its 5 bookmakers are my own deliberate selection, made to keep the file readable: every bettor has their own reference books, often the local operators of their country. Other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the extract from the same data, with the same checks.

---

## In this repository

| Path | What it is |
|---|---|
| `sample/` | The free 44-match sample: same files, same columns as the full product |
| `OEL_Verify_Before_You_Buy.ipynb` | *Verify before you buy*: every figure of the listing recomputed on the **full** product, outputs included |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/Other-European-Leagues-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer, and on [Kaggle](https://www.kaggle.com/datasets/oliviersportsdata/44-european-leagues-odds-with-pinnacle-sample).

---

## What's in this sample

| Table | Sample | Full product |
|---|---:|---:|
| Odds_Timestamped | 96,262 | 132,116,120 |
| Minute_Stats | 18,924 | 22,283,236 |
| Bookmaker_Snapshots | 2,916 | 4,705,054 |
| Lineups | 971 | 1,991,938 |
| Events | 1,091 | 1,962,298 |
| Team_Stats | 88 | 185,230 |
| Opening_Closing | 44 | 92,615 |
| Matches | 44 | 92,615 |

The 44 matches, one per league: for 41 leagues the most recent match (September 2026), picked among the league's
last matchdays as the one with the most complete data; for the other 3, a match chosen for what it shows: the Old Firm
shown quote by quote below, a play-off second leg decided on penalties, and a match whose kickoff time in the
source is a day late. 1 went to extra time, 1 to a penalty shoot-out.

| Country | League | Season | Stage | Date | Match | Result | Note |
|---|---|---|---|---|---|---|---|
| Albania | Kategoria Superiore | 2026/27 | Regular Season, matchday 4 | 2026-09-13 | AF Elbasani – FK Egnatia | 2-1 |  |
| Armenia | Armenian Premier League | 2026/27 | Regular Season, matchday 8 | 2026-09-20 | Shirak – Ararat Armenia | 1-3 |  |
| Austria | Austrian Bundesliga | 2026/27 | Regular Season, matchday 7 | 2026-09-20 | FC Salzburg – SK Sturm Graz | 3-0 |  |
| Azerbaijan | Azerbaijan Premier League | 2026/27 | Regular Season, matchday 6 | 2026-09-20 | FK Kapaz – FK Sumqayit | 1-1 |  |
| Belarus | Belarusian Premier League | 2026 | Regular Season, matchday 23 | 2026-09-20 | FC Vitebsk – Torpedo Zhodino | 6-0 | since 2022: Pinnacle only among the 5 books, no events, no minute stats |
| Belgium | Belgian Pro League | 2026/27 | Regular Season, matchday 7 | 2026-09-20 | KV Kortrijk – SK Beveren | 1-0 |  |
| Bosnia & Herzegovina | Premier League of Bosnia and Herzegovina | 2026/27 | Regular Season, matchday 8 | 2026-09-20 | FK Sarajevo – FK Sloga Doboj | 2-0 |  |
| Bulgaria | Bulgarian First League | 2026/27 | Regular Season, matchday 10 | 2026-09-20 | Lokomotiv Plovdiv – CSKA Sofia | 1-1 |  |
| Croatia | Croatian First Football League | 2026/27 | Regular Season, matchday 8 | 2026-09-20 | Dinamo Zagreb – NK Lokomotiva Zagreb | 3-2 |  |
| Cyprus | Cypriot First Division | 2026/27 | Regular Season, matchday 4 | 2026-09-20 | Omonia Aradippou – Olympiakos Nicosia | 1-1 |  |
| Czechia | Czech First League | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | Slavia Prague – Viktoria Plzen | 2-1 |  |
| Denmark | Danish Superliga | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | Viborg – FC Nordsjaelland | 4-1 |  |
| Estonia | Meistriliiga | 2026 | Regular Season, matchday 29 | 2026-09-20 | FC Flora Tallinn – Parnu JK Vaprus | 3-2 |  |
| Faroe Islands | Faroe Islands Premier League | 2026 | Regular Season, matchday 23 | 2026-09-19 | HB Torshavn – AB Argir | 4-1 |  |
| Finland | Veikkausliiga | 2026 | Regular Season | 2026-09-19 | VPS Vaasa – KuPS Kuopio | 0-2 |  |
| Georgia | Erovnuli Liga | 2026 | Regular Season, matchday 27 | 2026-09-21 | FC Spaeri – Dila Gori | 1-4 |  |
| Greece | Super League Greece | 2026/27 | Regular Season, matchday 5 | 2026-09-20 | Panetolikos – PAOK Salonika | 1-3 |  |
| Hungary | Nemzeti Bajnoksag I | 2026/27 | Regular Season, matchday 8 | 2026-09-20 | Nyiregyhaza Spartacus – Ferencvarosi TC | 1-1 |  |
| Iceland | Urvalsdeild karla | 2026 | Championship Round, matchday 2 | 2026-09-20 | IA Akranes – Breidablik | 4-1 |  |
| Ireland | League of Ireland Premier Division | 2026 | Regular Season, matchday 11 | 2026-09-25 | Galway United – Shelbourne | 1-1 |  |
| Israel | Israeli Premier League | 2026/27 | Regular Season, matchday 5 | 2026-09-19 | Beitar Jerusalem – Hapoel Haifa | 2-1 |  |
| Kazakhstan | Kazakhstan Premier League | 2026 | Regular Season, matchday 27 | 2026-09-18 | FK Aktobe – FK Ulytau | 2-2 |  |
| Latvia | Latvian Higher League | 2026 | Regular Season, matchday 31 | 2026-09-20 | FK Auda – RFS | 1-1 |  |
| Lithuania | A Lyga | 2026 | Regular Season, matchday 32 | 2026-09-20 | FK Siauliai – FK Kauno Zalgiris | 0-2 |  |
| Luxembourg | Luxembourg National Division | 2026/27 | Regular Season, matchday 8 | 2026-09-16 | Residence Walferdange – US Mondorf-Les-Bains | 2-1 |  |
| Malta | Maltese Premier League | 2026/27 | Regular Season, matchday 6 | 2026-09-20 | Balzan FC – Sliema Wanderers | 0-0 |  |
| Moldova | Moldovan Super Liga | 2026/27 | Regular Season, matchday 13 | 2026-09-20 | FC Real Sireti – FC Milsami | 1-2 |  |
| Montenegro | Montenegrin First League | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | FK Decic Tuzi – FK Mornar Bar | 1-1 |  |
| Netherlands | Eredivisie | 2025/26 | Play-Offs, leg 2 | 2026-05-23 | FC Volendam – Willem II | 1-2 · 1-2 aet · 4-5 pens · agg 3-3 | play-off second leg: extra time, penalties, aggregate |
| North Macedonia | Macedonian First League | 2026/27 | Regular Season, matchday 8 | 2026-09-23 | Bregalnica Stip – FK Skopje | 1-0 |  |
| Northern Ireland | NIFL Premiership | 2026/27 | Regular Season, matchday 9 | 2026-09-26 | Crusaders – Bangor FC | 2-1 |  |
| Norway | Eliteserien | 2026 | Regular Season, matchday 22 | 2026-09-20 | SK Brann – Bodo/Glimt | 2-1 |  |
| Poland | Ekstraklasa | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | Lech Poznan – Radomiak Radom | 5-1 |  |
| Romania | Liga I | 2026/27 | Regular Season, matchday 10 | 2026-09-21 | Petrolul Ploiesti – FK Csikszereda Miercurea Ciuc | 2-0 |  |
| Russia | Russian Premier League | 2026/27 | Regular Season, matchday 9 | 2026-09-17 | Dynamo Makhachkala – CSKA Moscow | 1-3 | since 2022: Pinnacle only among the 5 books, no events, no minute stats |
| Scotland | Scottish Premiership | 2025/26 | Regular Season, matchday 21 | 2026-01-03 | Celtic – Rangers | 1-3 | the match shown quote by quote below |
| Serbia | Serbian SuperLiga | 2026/27 | Regular Season, matchday 10 | 2026-09-20 | FK Zeleznicar Pancevo – FK Cukaricki | 2-1 |  |
| Slovakia | Slovak First League | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | Dunajska Streda – FC Spartak Trnava | 2-2 |  |
| Slovenia | Slovenian PrvaLiga | 2026/27 | Regular Season, matchday 10 | 2026-09-20 | NK Brinje Grosuplje – NK Radomlje | 2-1 |  |
| Sweden | Allsvenskan | 2024 | Regular Season, matchday 27 | 2024-10-21 | Hammarby – Djurgarden | 2-0 | kickoff in the source: 2024-10-21 12:00 UTC; played 2024-10-20, pre-match cut at the real start |
| Switzerland | Swiss Super League | 2026/27 | Regular Season, matchday 9 | 2026-09-20 | FC Lausanne-Sport – Lugano | 0-4 |  |
| Turkiye | Super Lig | 2026/27 | Regular Season, matchday 6 | 2026-09-20 | Goztepe – Caykur Rizespor | 2-2 |  |
| Ukraine | Ukrainian Premier League | 2026/27 | Regular Season, matchday 7 | 2026-09-20 | Shakhtar Donetsk – LNZ Lebedyn | 3-0 |  |
| Wales | Cymru Premier | 2026/27 | Regular Season, matchday 9 | 2026-09-29 | Cardiff MU – Haverfordwest County | 1-0 |  |

The top division of Albania, Armenia, Austria, Azerbaijan, Belarus, Belgium, Bosnia & Herzegovina, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Faroe Islands, Finland, Georgia, Greece, Hungary, Iceland, Ireland, Israel, Kazakhstan, Latvia, Lithuania, Luxembourg, Malta, Moldova, Montenegro, Netherlands, North Macedonia, Northern Ireland, Norway, Poland, Romania, Russia, Scotland, Serbia, Slovakia, Slovenia, Sweden, Switzerland, Turkiye, Ukraine and Wales: 482 league-seasons in the
full product, with season, stage (regular season, championship and relegation rounds, play-offs), matchday and leg
on every match. `OtherEurope_Coverage.csv` (in this sample too) gives the coverage of the full product, league by
league and season by season.

---

## Book coverage (full product)

Coverage is not uniform. Here is what each book actually priced.

| Book | Quotes | Matches with a FT 1X2 close | First match | Closing prices on |
|---|---:|---:|---|---|
| Bet365 | 93,727,479 | 87,234 (94.2 %) | 2016-08-28 | all 8 markets |
| Pinnacle | 6,428,108 | 66,673 (72.0 %) | 2018-09-27 | 1X2, Asian handicap, total goals |
| Unibet | 8,206,692 | 72,299 (78.1 %) | 2017-04-15 | 1X2, total goals |
| Betfair (Sportsbook) | 20,680,609 | 16,981 (18.3 %) | 2023-11-03 | 1X2 |
| Betsson | 3,073,232 | 32,196 (34.8 %) | 2022-07-03 | 1X2, total goals |

Split: **98,889,361 in-play** (74.9 %) · **33,226,759 pre-match** (25.1 %).

Markets: full-time 1X2, Asian handicap, total goals and total corners, and the same four for the
first half. Bookmakers are always named, never aggregated. The 37 other bookmakers are in
`Bookmaker_Snapshots`: their first and last pre-match snapshot, each with its time.

### Coverage over time

A bookmaker, or a table, is not in the source for the whole period. Computed month by month on the full product:

| Source | From | Gaps (months when fewer than half of the matches have it) | Stops for |
|---|---|---|---|
| Bet365 | 2016-08-28 | none | Belarus (after 2021-11-28), Russia (after 2022-03-07) |
| Pinnacle | 2018-09-27 | 2023-09 to 2023-11, 2026-07 to 2026-08 | - |
| Unibet | 2017-04-15 | 2026-07 to 2026-08 | Belarus (after 2021-11-28), Montenegro (after 2022-05-20), Russia (after 2022-03-07) |
| Betfair (Sportsbook) | 2023-11-03 | 2024-11 to 2025-08, 2026-07 to 2026-08 | - |
| Betsson | 2022-07-03 | 2026-06 to 2026-08 | - |
| Minute-by-minute statistics | 2017-06-12 | 2018-01 to 2019-09, 2026-06 to 2026-07 | Belarus (after 2021-11-28), Russia (after 2022-02-28) |

Bookmakers: a FT 1X2 closing price, counted on the leagues where the bookmaker was collected. A gap is a
calendar month in which fewer than half of the matches have it. *Stops for*: nothing after that date for that
league. The same table is in the README, and the notebook recomputes it from the files.

---

## Said plainly

Stated up front rather than discovered after paying.

- **Not collected for four leagues:** Belarus and Russia have no Betfair or Betsson, Moldova and North
  Macedonia no Unibet.
- **Russia since March 2022 and Belarus since its 2022 season:** no Bet365, no Unibet, no events and no
  minute-by-minute statistics in the source. Pinnacle, the other bookmakers' snapshots, the match sheet and the
  team statistics continue (lineups too for Russia).
- **Gaps in time:** Pinnacle 2023-09 to 2023-11 and 2026-07 to 2026-08; Unibet 2026-07 to 2026-08; Betfair (Sportsbook) 2024-11 to 2025-08 and 2026-07 to 2026-08; Betsson 2026-06 to 2026-08; minute stats 2018-01 to 2019-09 and 2026-06 to 2026-07. In July and August 2026, Bet365 is the only complete book.
- **A closing quote is the last pre-match price recorded.** Median gap to kickoff on FT 1X2: Pinnacle 5 min, Betfair 6 min, Betsson 11 min, Bet365 27 min, Unibet 3.0 h.
  That is why every book has its own closing time.
- **The other bookmakers' table is a dated snapshot, not a closing price:** the source keeps three
  snapshots per book (first price, around kickoff, last price). Check `Minutes_Before_Kickoff`.
- **Lineups are absent or almost absent for 15 leagues** (Albania, Armenia, Azerbaijan, Bosnia & Herzegovina, Georgia, Israel, Kazakhstan, Luxembourg, Latvia, Moldova, North Macedonia, Malta, Montenegro, Northern Ireland, Wales)
  and partial for 9 more (Belarus 7 %, Estonia 11 %, Faroe Islands 8 %, Hungary 9 %, Ireland 10 %, Iceland 9 %, Lithuania 12 %, Scotland 39 %, Serbia 28 %).
- **Data starts on 2016-08-28:** the first season of each league is partial (its first matchdays
  are missing). The last seasons stop at 2026-09-30.
- **184 source events were removed** (not played with the result awarded, duplicate ids, resumptions
  and replays of interrupted matches...), each listed with its evidence in `sample/README.md`. 15 matches
  the source flags as decided by the federation are kept: played to the end, score unchanged.
- **Odds are UTC and come from one provider.** No cross-provider reconciliation is claimed.

---

## What in-play looks like, in this sample

Celtic 1-3 Rangers, Scottish Premiership, 3 January 2026: Celtic led at
half-time, Rangers scored three in the second half. Bet365 full-time 1X2, in-play, around each goal. Every row
is in `sample/odds_timestamped/OtherEurope_Odds_Timestamped_SCO.csv.gz`.

| Timestamp (UTC) | Min | Score | Celtic | Draw | Rangers |
|---|---:|---|---:|---:|---:|
| 2026-01-03T12:32:16Z |  | 0-0 | 1.727 | 4.2 | 4.333 |
| 2026-01-03T12:50:38Z | 18 | 0-0 | 1.833 | 3.75 | 3.75 |
| 2026-01-03T12:51:52Z | 19 | 1-0 | 1.285 | 5.5 | 9.5 |
| 2026-01-03T13:19:14Z | 47 | 1-0 | 1.285 | 5 | 11 |
| 2026-01-03T13:19:18Z | 47 | 1-1 | suspended | | |
| 2026-01-03T13:19:57Z | 45 | 1-0 | 1.3 | 5 | 11 |
| 2026-01-03T13:41:07Z | 50 | 1-0 | 1.285 | 5 | 13 |
| 2026-01-03T13:41:12Z | 50 | 1-1 | suspended | | |
| 2026-01-03T13:49:11Z | 58 | 1-1 | 2.25 | 2.4 | 5 |
| 2026-01-03T13:49:45Z | 58 | 1-2 | suspended | | |
| 2026-01-03T13:49:51Z | 58 | 1-1 | 2.25 | 2.4 | 5 |
| 2026-01-03T13:49:54Z | 59 | 1-2 | suspended | | |
| 2026-01-03T14:01:43Z | 70 | 1-2 | suspended | | |
| 2026-01-03T14:03:14Z | 72 | 1-3 | 34 | 11 | 1.055 |

Twice the score sent with the quotes moves and comes back: a 1-1 shown in first-half added time, then
taken back (the half-time score is 1-0), and a 1-2 that flickers back to 1-1 for a few seconds at 58'. Quotes are
delivered as the bookmaker sent them, never smoothed: a suspended market is an empty price with `Suspended` = 1.

253 in-play Bet365 1X2 quotes on this match alone, 3,204 quotes from
the 5 books in all, and the lineups, the events, the team statistics and the minute-by-minute statistics of the
same match in the other tables.

```python
import pandas as pd

o = pd.read_csv("sample/odds_timestamped/OtherEurope_Odds_Timestamped_SCO.csv.gz", dtype={"Match_ID": str})
live = o[(o.Match_ID == "10132409") & (o.Book == "Bet365") &
         (o.Market == "FT_1X2") & (o.Phase == "In-play")]
print(live[["Timestamp_UTC", "Minute", "Score_Home", "Score_Away",
            "Price_Home", "Price_Draw", "Price_Away", "Suspended"]].to_string())
```

---

## Eight tables, one key

Everything joins on `Match_ID`. No fuzzy name matching.

| File | One row per | Key content |
|---|---|---|
| `OtherEurope_Matches.csv` / `.xlsx` | match | season, stage, matchday, leg, kickoff, scores HT / 90' / AET / penalties, aggregate, table positions, formations, managers, referee, venue |
| `OtherEurope_Opening_Closing_Odds.csv` / `.xlsx` | match | open and close per book and market, each with its time |
| `odds_timestamped/` (44 × `.csv.gz`) | price update | book, market, phase, prices, line, score, clock, suspension, UTC, epoch |
| `bookmaker_snapshots/` (44 × `.csv.gz`) | snapshot | 37 more books: first and last pre-match snapshot, with minutes before kickoff |
| `OtherEurope_Team_Stats.csv` / `.xlsx` | match × team | 29 metrics incl. xG |
| `lineups/` (44 × `.csv.gz`) | player × match | starters, subs, shirt, position |
| `events/` (44 × `.csv.gz`) | event | 13 event types with minute and player |
| `minute_stats/` (44 × `.csv.gz`) | stat × minute | running stats minute by minute |

Plus `OtherEurope_Coverage.csv` / `.xlsx`: one row per league and season, coverage of every table and book in %.

The complete column dictionary, the seasons and stages of every league, the coverage tables and the integrity
notes are in `sample/README.md`, the README shipped with the product.

**Nothing a spreadsheet can reinterpret.** Scores, minutes and shoot-outs are separate integer
columns. Timestamps are full ISO 8601 with the T and the Z, plus an epoch. Formations are digits
(4231 = 4-2-3-1), so 4-4-2 never becomes 4 April 2002. Seasons read 2016/17 or 2019. Every cell
was audited against Excel auto-conversion patterns at write time: zero risky cells. A closing price
is never an in-play price.

---

## Licence

Sample: free to explore and evaluate.
Full product: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, I can also prepare a short tailored sample once we have agreed on the scope and the price: up to 25 matches, either from a list of your choice or picked at random by me within the scope described in your message. Larger or multi-season custom extracts are paid services.**

A question before buying: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Gumroad](https://sportsdataolivier.gumroad.com/l/aplpqd?utm_source=github&utm_medium=repo&utm_campaign=oel_premium&utm_content=readme_bottom)** 👈

---

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
