# Motherwell 0, Kilmarnock 1: 61% of the ball, a goalkeeper sent off, and a first home defeat to Killie on file

> Date: 2026-12-05
> Author: MotherwellFC match pipeline

## Question

What happened against Kilmarnock at Fir Park, and what does it say about where Motherwell are?

## Data

Stat pack `data/processed/motherwell/statpacks/2026-12-05_401878316.json` (generated 2026-12-06T11:33:16Z; ESPN box score ✓, xG ✗, market ✗). The pack notes the football-data.co.uk row was not yet published, so there is no xG and no pre-match price for this match.

## Results

### Match story — Kiltie before the break, Paulsen off after it, and four changes at once that changed nothing

Motherwell lost 1-0 to the bottom side at Fir Park in front of 6,473 (no referee in the pack). Greg Kiltie scored in the 42nd minute, Ieuan Owen with the assist, and that was the only goal in the event list. The match turned again in the 61st, when Alex Paulsen was shown a straight red card according to the events, with no preceding yellow. Four minutes later Alfred Johansson made four substitutions at once: Dylan Levitt, Regan Charles-Cook, Eythor Bjørgolfsson and Matty Connolly for Oscar Priestman, Jardell Kanga, Tawanda Maswanhise and Seb Palmer-Houlden. The data does not record who went in goal; Willy Gabriel Vogt Veigantes stayed on the bench. Joseph Hodge was booked in the 67th, Alexander Lowry replaced Lukas Fadinger in the 73rd, and Kilmarnock made their changes late: Erik Ring in the 75th, Rory McKenzie for Tyreece John-Jules in the 81st, Cole Coughlin for Kiltie in the second minute of stoppage time. Ring was booked in the 85th, Bjørgolfsson in the 89th and Emmanuel Longelo in the fourth minute of added time. Motherwell set up 4-2-3-1 with Paul McGinn alongside Jake Girdwood-Reich at centre-back, Hodge and Priestman in the pivot, Fadinger behind Palmer-Houlden, and Kanga and Maswanhise wide. Kilmarnock played 4-4-2.

![Match figure](reports/motherwell/figures/2026-12-05_vs-kilmarnock.png)

### What the numbers say — possession without penetration, and a bottom side that cleared everything

Motherwell had 61.4% of the ball and completed 548 of 638 passes to Kilmarnock's 324 of 405, won 5 corners to 1, and still took fewer shots: 12 to Kilmarnock's 16, with 4 on target to 5. Kilmarnock made 38 clearances to Motherwell's 13 and blocked 5 shots to Motherwell's 2, which is the shape of a side sitting deep and clearing its lines. Both goalkeepers were credited with 4 saves. Fouls were 9 to 7, and the card count was three yellows and a red for Motherwell against one yellow for Kilmarnock. With ten men from the 61st minute Motherwell were playing the last half-hour a man short, which the possession figure, measured across the whole match, flatters.

xG is not available for this match: the football-data.co.uk row had not been published when the pack was built, so there is no expected-goals or expected-points figure here, and no pre-match market price either.

### Personnel and usage — Kiltie five shots again, nobody in claret with more than two, and McGinn's first start since September

Kiltie had 5 shots with 3 on target and scored, which makes it three goals in two matches against Motherwell this season after his double at Rugby Park in October; Owen had 3 shots and the assist, Joe Hugill 3 shots. For Motherwell, Girdwood-Reich, Kanga and Lowry had 2 shots each and nobody had more; the only shots on target were one apiece from Hodge, Bjørgolfsson and Charles-Cook, two of them substitutes. No Motherwell player was credited with an assist and none scored.

Sixteen Motherwell players were used. Paulsen's estimated 90 minutes in the pack do not account for the red card; McGinn, Girdwood-Reich, Longelo, Tom Sparrow and Hodge played the full match, Fadinger an estimated 73, Priestman, Palmer-Houlden, Kanga and Maswanhise 65, the four 65th-minute substitutes 25 and Lowry 17. Minutes are estimates from substitution times. McGinn's start at centre-back was his first league start since before the October international break, none of the previous nine packs having him in the XI, with Martin Moormann on the bench unused; Callum Hendry was absent after his red card at Falkirk, which previews had [reported as a suspension](https://sports.yahoo.com/soccer/articles/motherwell-v-kilmarnock-team-news-201418135.html). Jordan McGhee and Mikey Booth were also unused.

### Where this leaves the season — eighth, five home defeats, and the Fir Park record against Kilmarnock gone

Seventeen league matches: 4-5-8, 17 points, 1.00 per game, 20 scored and 25 conceded, with a home record of 3-1-5. The last five read DLWDL for 5 points, 6 scored and 5 conceded. Across the four of those matches with xG, Motherwell created 4.82 and allowed 6.48, a difference of -1.66 and 4.88 expected points against the 5 taken in those four. The season figure, covering 15 of 17 matches, is 20.47 for and 23.11 against, with 20.56 expected points against 17.

The table as fetched with the ESPN summary, and the committed `table.csv`, both have Motherwell 8th of 12 on 17 points, three behind Dundee and St Johnstone, level on points with Aberdeen, Hibernian and St Mirren, and two above Kilmarnock, who have moved to 15. The history file had Motherwell unbeaten in eight home meetings with Kilmarnock since 2022-23, four wins and four draws; this is the first home defeat to them on file.

## Limitations

One match; vendor box score; estimated minutes, which do not reflect the red card; no xG, no market price and no referee in the pack. The goalkeeper after Paulsen's dismissal is not recorded in the data.

## Takeaway

Motherwell lost at home to the bottom side with 61% of the ball and 548 completed passes, out-shot 16 to 12 by a Kilmarnock team that made 38 clearances and scored through Kiltie, who now has three goals in two meetings this season. Paulsen's 61st-minute red card made the last half-hour a chase with ten men, and the four substitutes who came on together produced two of Motherwell's four shots on target but no goal. The defeat drops Motherwell to 8th, still on 17 points with three other clubs, and ends an eight-match unbeaten home record against Kilmarnock in the history file.

## Next iteration

Hearts away at Tynecastle on 13 December, per `fixtures.csv`, with Paulsen's availability to be confirmed.
