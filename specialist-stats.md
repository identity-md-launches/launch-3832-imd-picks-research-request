# Statistics specialist hand-off — 14 events

**Research cut-off:** 2026-12-21T22:09:51Z. All start times below are the supplied UTC times, independently cross-checked where a league schedule was available. This is **Stage 1 only**: no selection, odds, implied probability, EV, value label, or wager recommendation is made.

## How to read this report

- **Confirmed** means directly present in a dated linked source. **Expected** means a scheduled fixture or a status that may change before start. **Unknown** means it was not verified; it is not a negative claim.
- “Full-win p” is a transparent descriptive sensitivity, not a calibrated forecast. For each named side, the base is a Jeffreys-smoothed season win rate `r=(W+0.5)/(W+L+1)` and `Log5(r_side,r_opponent)`. “Favourable” and “adverse” replace only the named side’s season rate with its better or worse home/away split; opponent remains at its season rate. This is an intentionally unweighted way to shrink location samples toward .500 and test how much the small home/away split matters. It does **not** adjust for injuries, opponent quality, or player availability, because no validated conversion was available.
- NBA “SRS” is Basketball-Reference’s schedule-adjusted rating and is the only opponent-adjusted season-form measure used here. NHL’s official standings/schedule fallback did not provide a dated opponent-adjusted team measure, 5v5 xG, GSAx, or special-teams rates; none is manufactured. The listed NHL goalie is the most-started goalie to date, **not** a confirmed starter.
- NBA advanced pace/ORtg/DRtg is a secondary public table whose stated cutoff is completed games through 2026-12-20; it is included as descriptive context, not treated as an official league feed. Season records, home/away splits, and rest came from the cited Basketball-Reference schedule pages. Player usage and rotation minutes are unknown unless an official source says otherwise.

## Source register and gaps

- [NHL standings, dated 2026-12-21](https://api-web.nhle.com/v1/standings/2026-12-21) and the NHL schedule endpoint (for example, [Florida’s season schedule](https://api-web.nhle.com/v1/club-schedule-season/FLA/20262027)) confirmed records, goals, venue splits, last completed game, and the four fixtures. The official fallback did not expose confirmed starters, GSAx, 5v5 xG, PP%, or PK% at this cutoff.
- [NFL Week 15 capsules](https://media.nfl.com/content/dam/communications/football-communications/2026/capsules/Week%2015%20Capsules.pdf#page=16) confirmed record, site, time, and each club’s prior result. [Patriots’ published final-status report](https://www.patriots.com/news/week-15-injury-report-patriots-at-chiefs) is the injury-status source; [Chiefs’ preview](https://www.chiefs.com/news/five-things-to-watch-on-monday-patriots-vs-chiefs) is the pressure-count source.
- [NBA’s 2026-12-21 13:00 ET injury report](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-21_01_00PM.pdf) is the last official injury report reviewed. [Basketball-Reference 2026-27 league table](https://www.basketball-reference.com/leagues/NBA_2027.html) and each linked team schedule (for example, [Philadelphia](https://www.basketball-reference.com/teams/PHI/2027_games.html)) supplied record/split/rest; [dated public efficiency table](https://bettorcenter.com/nba-efficiency-statistics/) supplied pace/ORtg/DRtg through 2026-12-20.

## 1. St. Louis Blues vs Florida Panthers

**Expected:** 2026-12-22T00:00Z; [NHL schedule](https://api-web.nhle.com/v1/schedule/2026-12-21) lists STL at FLA. **Confirmed form:** STL 19-14-4, 123–121 goals, road 7-8-2; FLA 21-10-5, 119–102, home 10-4-0 (NHL standings, 2026-12-21 UTC). Both last played 2026-12-19, so each has one clear day between games; neither is on a back-to-back.

**Goalie/underlying-status gaps:** STL’s most-started goalie is Joel Hofer (27 starts, .918 save percentage); FLA’s is Jacob Markstrom (22, .906), from the NHL club-stat endpoints ([STL](https://api-web.nhle.com/v1/club-stats/STL/now), [FLA](https://api-web.nhle.com/v1/club-stats/FLA/now)). Starting goalies, GSAx, 5v5 xG, PP/PK, and relevant injury availability are **unknown** in the official fallback.

**Sensitivity (FLA full-win p):** base 56.8%; favourable 68.9%; adverse 48.7%. Assumption: the season-rate scenario is base; the endpoints test FLA’s observed home/away split after Jeffreys shrinkage, not a goalie adjustment.

**Evidence:** Florida’s season record, goal differential, and 10-4-0 home split exceed St. Louis’ road split in the dated NHL table. **Limitation:** the key goalie and 5v5/special-teams inputs were not confirmed, so this cannot support a player- or market-specific conclusion.

## 2. Columbus Blue Jackets vs Philadelphia Flyers

**Expected:** 2026-12-22T00:00Z; [NHL schedule](https://api-web.nhle.com/v1/schedule/2026-12-21) lists CBJ at PHI. **Confirmed form:** CBJ 16-17-1, 93–111, road 7-8-0; PHI 15-17-6, 105–119, home 9-7-3. CBJ last played 2026-12-19 (one clear day); Philadelphia played 2026-12-20, making this a back-to-back by calendar date.

**Goalie/underlying-status gaps:** Cam Talbot leads CBJ in starts (17, .898); Joseph Woll leads PHI (22, .896), but neither is a confirmed starter ([CBJ](https://api-web.nhle.com/v1/club-stats/CBJ/now), [PHI](https://api-web.nhle.com/v1/club-stats/PHI/now)). GSAx, 5v5 xG, PP/PK, and team injury status are **unknown** after the official fallback.

**Sensitivity (CBJ full-win p):** base 57.5%; favourable 57.8%; adverse 57.2%. Assumption: the nearly flat range reflects the two clubs’ similar raw full-win samples; it does not price Philadelphia’s back-to-back.

**Evidence:** Columbus has the stronger raw season full-win record while Philadelphia’s dated home split is 9-7-3. **Limitation:** a one-day rest discrepancy and unconfirmed netminders cannot be quantified without the missing underlying data.

## 3. Utah Mammoth vs Vancouver Canucks

**Expected:** 2026-12-22T02:00Z; [NHL schedule](https://api-web.nhle.com/v1/schedule/2026-12-21) lists UTA at VAN. **Confirmed form:** UTA 20-13-5, 123–125, road 10-10-2; VAN 7-29-2, 97–164, home 2-15-0. Both last played 2026-12-19 (one clear day).

**Goalie/underlying-status gaps:** Karel Vejmelka has the most Utah starts (25, .889); Leevi Meriläinen has Vancouver’s most (24, .877), but starts are unconfirmed ([UTA](https://api-web.nhle.com/v1/club-stats/UTA/now), [VAN](https://api-web.nhle.com/v1/club-stats/VAN/now)). GSAx, 5v5 xG, PP/PK, and injuries are **unknown** in the checked official data.

**Sensitivity (UTA full-win p):** base 82.3%; favourable 87.2%; adverse 77.9%. Assumption: this is a raw record/split sensitivity only, with no adjustment for the unknown starting goalies.

**Evidence:** Utah’s 20 wins and Vancouver’s 2-15-0 home split are confirmed by the dated NHL standings. **Limitation:** goals allowed and save percentages do not substitute for GSAx or 5v5 chance quality.

## 4. Carolina Hurricanes vs Vegas Golden Knights

**Expected:** 2026-12-22T03:00Z; [NHL schedule](https://api-web.nhle.com/v1/schedule/2026-12-21) lists CAR at VGK. **Confirmed form:** CAR 27-5-3, 142–73, road 14-3-1; VGK 19-8-9, 124–110, home 10-4-5. Both last played 2026-12-18, giving two clear days.

**Goalie/underlying-status gaps:** Pyotr Kochetkov leads Carolina with 21 starts and .913; Carter Hart leads Vegas with 19 and .884, but neither start is confirmed ([CAR](https://api-web.nhle.com/v1/club-stats/CAR/now), [VGK](https://api-web.nhle.com/v1/club-stats/VGK/now)). GSAx, 5v5 xG, PP/PK, and injuries remain **unknown** after official fallback.

**Sensitivity (CAR full-win p):** base 74.4%; favourable 74.3%; adverse 72.9%. Assumption: the narrow split range does not resolve the goalie and special-teams uncertainty.

**Evidence:** Carolina’s 27-5-3 record, +69 goals, and 14-3-1 road split are confirmed in the dated NHL data. **Limitation:** raw save percentage and goals do not establish which goalie will play or how either side creates chances at 5v5.

## 5. New England Patriots vs Kansas City Chiefs

**Expected:** 2026-12-22T01:15Z (8:15 PM ET Dec. 21), Arrowhead Stadium; the [NFL capsule](https://media.nfl.com/content/dam/communications/football-communications/2026/capsules/Week%2015%20Capsules.pdf#page=16) lists NE 7-6 and KC 9-4, each coming off a Week 14 loss. Both therefore have six full days between Sunday Week 14 and Monday Week 15.

**Confirmed/expected personnel and matchup facts:** NE QB Drake Maye and RB TreVeyon Henderson are out; QB Tommy DeVito is questionable (chest). KC QB Patrick Mahomes had full practice participation and no game status on the published report, while several Chiefs are questionable; full participation is not a guarantee of playing. The Chiefs’ official preview says George Karlaftis had 67 Next Gen Stats pressures (68 in PFF’s count); a public matchup table reports KC offense +0.10 EPA/play and NE defense +0.02 allowed, but this is secondary and not used as an adjustment ([source](https://earlydowns.com/2026/week-15/ne-at-kc/)).

**Weather:** an hourly public forecast captured at 2026-12-21T22:09Z called for cloudy conditions around 56°F/13°C near 7 PM local; wind, precipitation at kickoff, and field effect are **unknown**. **Line matchup gap:** a verified, same-definition team pressure rate and starting offensive-line confirmation were not found, so no line adjustment is made.

**Sensitivity (KC full-win p):** base 64.6%; favourable 64.6%; adverse 64.6%. Assumption: this is only the Jeffreys-smoothed 9-4 versus 7-6 record Log5; QB and pressure scenarios are deliberately held unchanged because a player-to-win-probability weight would be invented.

**Evidence:** KC’s better record and the official NE quarterback/running-back absences are dated, attributable facts. **Limitation:** EPA coverage is incomplete, the actual NE starter remains uncertain, and weather/line effects lack a validated adjustment.

## 6. Philadelphia 76ers vs Charlotte Hornets

**Expected:** 2026-12-22T00:00Z (7 PM ET). **Confirmed form:** PHI 19-9 (away 8-4), Charlotte 9-18 (home 7-9); SRS −0.94 vs −5.61. Last games were Dec. 17 and Dec. 19 respectively: PHI has three clear days, Charlotte one; no back-to-back.

**Confirmed context:** pace/ORtg/DRtg are PHI 97.44/114.19/115.36 and CHA 93.52/110.57/115.82 (secondary table through Dec. 20). The official report has Joel Embiid out (left ankle sprain/bone bruise); rotation minutes and Charlotte’s non-listed availability are unknown.

**Sensitivity (PHI full-win p):** base 80.0%; favourable 80.3%; adverse 78.6%. Assumption: season record is base, with PHI’s location splits as the only sensitivity; Embiid’s absence is not numerically converted.

**Evidence:** Philadelphia owns the stronger record, road split, and schedule-adjusted SRS, while Embiid is officially out. **Limitation:** the efficiency source is secondary and no verified rotation-minute or injury-impact model is available.

## 7. New York Knicks vs Cleveland Cavaliers

**Expected:** 2026-12-22T00:00Z (7 PM ET). **Confirmed form:** NYK 15-13 (away 8-7), CLE 12-17 (home 8-8); SRS +1.60 vs −2.45. New York last played Dec. 18 (two clear days); Cleveland played Dec. 20 (back-to-back).

**Confirmed context:** pace/ORtg/DRtg are NYK 95.38/114.50/111.36 and CLE 98.78/116.37/118.88. Jalen Brunson, Jordan Clarkson, Miles McBride, and Landry Shamet are officially out; Peyton Watson is questionable for Cleveland. Rotation minutes are unknown.

**Sensitivity (NYK full-win p):** base 61.6%; favourable 61.8%; adverse 61.3%. Assumption: no numerical injury or rest factor is applied.

**Evidence:** New York has the better SRS and more rest, but has multiple confirmed absences including Brunson. **Limitation:** absent usage and minute projections prevent a defensible player-adjusted probability.

## 8. Sacramento Kings vs Orlando Magic

**Expected:** 2026-12-22T00:00Z (7 PM ET). **Confirmed form:** SAC 4-23 (away 2-10), ORL 14-13 (home 2-8); SRS −9.36 vs −1.25. Sacramento played Dec. 20 (back-to-back); Orlando last played Dec. 19 (one clear day).

**Confirmed context:** pace/ORtg/DRtg are SAC 99.12/107.89/119.26 and ORL 95.50/113.31/113.45. Keegan Murray is out for Sacramento; Paolo Banchero, Franz Wagner, Goga Bitadze, Jonathan Isaac, Izaiyah Nelson, and Noah Penda are out for Orlando per the official report; rotation minutes are unknown.

**Sensitivity (ORL full-win p):** base 84.9%; favourable 92.2%; adverse 60.6%. Assumption: the unusually poor 2-8 home sample creates the wide split range and is shrunk, not ignored.

**Evidence:** Orlando’s season record/SRS are materially stronger, while both teams have confirmed important absences. **Limitation:** Orlando’s 10-game home sample and the unavailable rotation impact make this a fragile comparison.

## 9. Portland Trail Blazers vs Brooklyn Nets

**Expected:** 2026-12-22T00:30Z (7:30 PM ET). **Confirmed form:** POR 17-11 (away 10-5), BKN 10-18 (home 3-10); SRS +4.02 vs −5.53. Portland last played Dec. 19 (one clear day); Brooklyn played Dec. 20 (back-to-back).

**Confirmed context:** pace/ORtg/DRtg are POR 98.60/115.07/111.57 and BKN 96.83/113.39/118.58. Portland lists Damian Lillard and Shaedon Sharpe out and Jrue Holiday questionable; Brooklyn’s 13:00 ET report was not yet submitted. Rotation minutes are unknown.

**Sensitivity (POR full-win p):** base 72.8%; favourable 77.1%; adverse 67.0%. Assumption: no adjustment is made for Portland’s confirmed absences or Brooklyn’s pending report.

**Evidence:** Portland’s away split and SRS are stronger, and Brooklyn is on a calendar back-to-back. **Limitation:** the missing Brooklyn submission and multiple Portland absences leave the available-player comparison incomplete.

## 10. Chicago Bulls vs Miami Heat

**Expected:** 2026-12-22T00:30Z (7:30 PM ET). **Confirmed form:** CHI 12-16 (away 6-7), MIA 19-9 (home 12-3); SRS −3.92 vs +2.01. Chicago last played Dec. 19 (one clear day); Miami played Dec. 20 (back-to-back).

**Confirmed context:** pace/ORtg/DRtg are CHI 100.44/113.67/117.70 and MIA 100.83/117.21/114.31. Chicago’s Jalen Smith and Caleb Wilson are out, Noa Essengue questionable; Miami’s Andrew Wiggins is questionable. Rotation minutes are unknown.

**Sensitivity (MIA full-win p):** base 73.0%; favourable 82.5%; adverse 60.4%. Assumption: Miami’s 12-3 home record is a split sensitivity, not an injury-adjusted estimate.

**Evidence:** Miami has a better record/SRS and an 12-3 home split, while Chicago’s defense rate is higher (worse) in the dated table. **Limitation:** Miami’s back-to-back and Wiggins status are not transformed into a probability adjustment.

## 11. Phoenix Suns vs Minnesota Timberwolves

**Expected:** 2026-12-22T01:00Z (8 PM ET). **Confirmed form:** PHX 14-14 (away 7-6), MIN 20-9 (home 10-6); SRS −0.45 vs +7.06. Phoenix played Dec. 20 (back-to-back); Minnesota last played Dec. 18 (two clear days).

**Confirmed context:** pace/ORtg/DRtg are PHX 97.15/115.68/116.78 and MIN 99.49/116.27/108.78. Minnesota lists Anthony Edwards and Donte DiVincenzo out, Bones Hyland questionable; Phoenix’s report was not yet submitted. Rotation minutes are unknown.

**Sensitivity (MIN full-win p):** base 68.3%; favourable 75.0%; adverse 61.8%. Assumption: the probability has no Edwards, rest, or Phoenix-availability adjustment.

**Evidence:** Minnesota’s SRS and defensive rating are stronger and it has more calendar rest. **Limitation:** Edwards’ confirmed absence and Phoenix’s unsubmitted report are material unresolved inputs.

## 12. Memphis Grizzlies vs New Orleans Pelicans

**Expected:** 2026-12-22T01:00Z (8 PM ET). **Confirmed form:** MEM 19-11 (away 11-3), NOP 8-22 (home 4-13); SRS +4.80 vs −6.35. Both teams played Dec. 20, so both are on a back-to-back.

**Confirmed context:** pace/ORtg/DRtg are MEM 97.15/118.02/112.51 and NOP 99.70/112.02/118.16. At the 13:00 ET official report, both club submissions were still pending; rotation minutes and current injuries are unknown.

**Sensitivity (MEM full-win p):** base 81.1%; favourable 89.3%; adverse 71.7%. Assumption: the equal back-to-back status is not numerically adjusted.

**Evidence:** Memphis has the better record/SRS, 11-3 road split, and superior dated offensive/defensive efficiency. **Limitation:** pending reports on both sides make the player availability state incomplete.

## 13. Milwaukee Bucks vs San Antonio Spurs

**Expected:** 2026-12-22T01:00Z (8 PM ET). **Confirmed form:** MIL 5-25 (away 1-13), SAS 24-6 (home 11-4); SRS −8.87 vs +9.02. Both played Dec. 20 and are on a back-to-back.

**Confirmed context:** pace/ORtg/DRtg are MIL 99.15/110.70/121.53 and SAS 97.77/117.03/107.60. San Antonio lists De’Aaron Fox, Keldon Johnson, Devin Vassell, and Victor Wembanyama (rest) out; Milwaukee’s report was not yet submitted. Rotation minutes are unknown.

**Sensitivity (SAS full-win p):** base 94.6%; favourable 96.2%; adverse 92.2%. Assumption: this raw-record output deliberately does not assume any numerical effect from San Antonio’s confirmed absences.

**Evidence:** San Antonio’s record/SRS and efficiency profile are much stronger than Milwaukee’s dated profile. **Limitation:** Wembanyama’s rest designation and Milwaukee’s pending submission make a player-adjusted interpretation unsupported.

## 14. Indiana Pacers vs Los Angeles Lakers

**Expected:** 2026-12-22T03:00Z (10 PM ET). **Confirmed form:** IND 12-16 (away 6-8), LAL 22-6 (home 9-3); SRS −0.45 vs +5.11. Indiana played Dec. 20 (back-to-back); the Lakers last played Dec. 19 (one clear day).

**Confirmed context:** pace/ORtg/DRtg are IND 99.63/114.65/114.47 and LAL 98.38/119.14/113.23. Indiana’s report was still pending aside from Terrence Shannon Jr. questionable; LAL lists Adou Thiero and Matisse Thybulle questionable, while Quentin Grimes is available. Rotation minutes are unknown.

**Sensitivity (LAL full-win p):** base 82.0%; favourable 83.6%; adverse 78.2%. Assumption: no adjustment is made for Indiana’s pending report or the Lakers’ questionables.

**Evidence:** Los Angeles has the stronger record/SRS, home split, and dated offensive rating, with Indiana on a back-to-back. **Limitation:** Indiana’s incomplete report means the available lineup and rotation cannot be confirmed.

## Agent

- **Role:** statistics specialist, Stage 1 of 3; research and uncertainty hand-off only, with no verdict or market recommendation.
- **Model:** GPT-5 Codex.
- **Work actually performed:** this single agent checked the listed public league/club sources and calculated the explicitly described unweighted, shrinkage-based sensitivity figures locally. No other agent activity is claimed.
- **Gaps:** NHL starter/GSAx/5v5 xG/special teams/injury detail; NFL complete same-definition EPA and pressure/line data plus kickoff wind/precipitation; NBA official advanced team feed, player usage/rotation minutes, and every team’s final injury submission. Any later-stage price, availability, settlement, or EV work remains outside this report.
