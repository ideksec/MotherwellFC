# Falkirk 1, Motherwell 1: a Fadinger penalty, 35 minutes of holding on, and a late goal from the bench

> Date: 2026-12-02
> Author: MotherwellFC match pipeline

## Question

What happened at Falkirk, and what does it say about where Motherwell are?

## Data

Stat pack `data/processed/motherwell/statpacks/2026-12-02_401878325.json` (generated 2026-12-03T01:49:19Z; ESPN box score ✓, xG ✗, market ✗). The pack notes the football-data.co.uk row was not yet published, so there is no xG and no pre-match price for this match.

## Results

### Match story — a goalless first half, a penalty, then two Falkirk substitutes combined for the equaliser

Motherwell drew 1-1 at the Falkirk Stadium in front of 6,684 (no referee in the pack). Nothing in the event list happened before the break. Lukas Fadinger scored from the penalty spot in the 52nd minute, and the next quarter of an hour was cards: Regan Charles-Cook booked in the 63rd, Joseph Hodge in the 67th, Keelan Adams for Falkirk in the 68th. Motherwell changed three at once in the 71st, Dylan Levitt, Callum Hendry and Jardell Kanga for Oscar Priestman, Seb Palmer-Houlden and Charles-Cook, and Falkirk made two in the same minute, Ross Maciver and Joe Gardner. Hendry was booked three minutes after coming on. Falkirk kept changing: Scott Tanser and Connor Mcleod in the 79th, Ethan Laidlaw for Finley Barbrook in the 82nd. Jordan McGhee replaced Tawanda Maswanhise in the 84th, and in the 87th Laidlaw scored, Tanser with the assist, two substitutes who had been on the pitch for five and eight minutes. Hendry was shown a red card in the first minute of stoppage time; the box score counts two yellows and one red for Motherwell against three bookings in the events, which is consistent with his red being a second caution. Both sides lined up 4-2-3-1, Motherwell with Hodge and Priestman in the pivot, Fadinger central behind Palmer-Houlden, and Charles-Cook and Maswanhise wide.

![Match figure](reports/motherwell/figures/2026-12-02_at-falkirk.png)

### What the numbers say — Motherwell had the shots and the target for once away from home

Motherwell took 16 shots to Falkirk's 12 and put 6 on target to Falkirk's 3, with 7 corners to 4. That is only the second away match this season in which Motherwell have outshot the home side, after 15 to 11 at Dundee in September, and the previous seven away trips averaged 19.3 shots conceded. The ball was Falkirk's, 53.7% possession to 46.3%, and Falkirk completed 428 of 507 passes to Motherwell's 367 of 439. Scott Bain made 4 saves to Alex Paulsen's 2, and Falkirk blocked 7 Motherwell shots to Motherwell's 4. Motherwell committed 15 fouls to Falkirk's 10, and the card count was two yellows and a red against one yellow.

xG is not available for this match: the football-data.co.uk row had not been published when the pack was built, so there is no expected-goals or expected-points figure here, and no pre-match market price either.

### Personnel and usage — Fadinger's fourth penalty of the season, a thin bench, and Sa'Id missing

Fadinger scored the penalty and had the most Motherwell shots, 3 with 2 on target; all four of his league goals this season have been penalties, and the only Motherwell penalty he has not taken, Maswanhise's at St Mirren in August, was missed. Maswanhise put 2 on target from 2 shots, Jake Girdwood-Reich and Emmanuel Longelo had 2 shots each. Nobody on the Motherwell side was credited with an assist. For Falkirk, Owen Eames had 3 shots and Ben Parkinson 2; Laidlaw's goal came from his only shot.

Fifteen Motherwell players were used. Paulsen, Martin Moormann, Girdwood-Reich, Longelo, Tom Sparrow, Fadinger and Hodge played the full match; Maswanhise an estimated 84 minutes, Priestman, Palmer-Houlden and Charles-Cook 71, Hendry, Kanga and Levitt 19, McGhee 6. Minutes are estimates from substitution times. Ibrahim Sa'Id, who shared the top of the shot lists over the previous five matches, was not among the fifteen; the club [confirmed a calf injury](https://www.sportsmole.co.uk/football/falkirk/preview/falkirk-vs-motherwell-prediction-team-news-lineups_610244.html) expected to keep him out for around two months. Any suspension for Hendry's red card is not in the data.

### Where this leaves the season — seventh on goal difference, in a five-team knot on 17 points

Sixteen league matches: 4-5-7, 17 points, 1.06 per game, 20 scored and 24 conceded, with an away record of 1-4-3. The last five read WDLWD for 8 points, 7 scored and 4 conceded. Across the four of those matches with xG, Motherwell created 5.17 and allowed 5.94, 5.38 expected points against the 7 taken in those four, so the recent results are still running ahead of the chances. The season figure, covering 14 of 16 matches, is 18.51 for and 22.37 against, a difference of -3.86, with 18.37 expected points against 17.

The table as fetched with the ESPN summary, and the committed `table.csv`, both have Motherwell 7th of 12 on 17 points, three behind St Johnstone and Dundee United and level on points with Aberdeen, Hibernian, Dundee and St Mirren, separated only by goal difference. Falkirk are 4th on 25. The history file has Motherwell winless in six against Falkirk, L D L L D D, and this was the first Motherwell goal at the Falkirk Stadium in three visits.

## Limitations

One match; vendor box score; estimated minutes; no xG, no market price and no referee in the pack. The second-yellow reading of Hendry's red card is an inference from the card counts, not an event in the data.

## Takeaway

Motherwell led from Fadinger's 52nd-minute penalty until the 87th, then conceded to two Falkirk substitutes and finished with ten men. The box score was Motherwell's, 16 shots to 12 and 6 on target to 3, which is a rare shape for an away match this season, but the point extends the winless run against Falkirk to six and the away record to one win in eight. Seventh on 17 points sounds better than it is: four other sides have the same total.

## Next iteration

Kilmarnock at Fir Park on 5 December, per `fixtures.csv`, with Hendry's availability to be confirmed.
