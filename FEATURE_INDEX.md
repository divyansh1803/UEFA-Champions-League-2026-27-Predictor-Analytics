# Feature Index

This index records the feature areas explicitly described by the current Champions League repository README. It is not a source-code inventory because the current repository snapshot does not include the frontend `src/` directory.

| Feature area | README-described scope | Verification status |
|---|---|---|
| League-phase standings | 36 clubs, eight matches per club, table metrics | README-described |
| Team performance | Scoring, defence, form, home/away comparisons | README-described |
| Qualification scenarios | Direct Round of 16, play-off and elimination positions | README-described |
| Match prediction | Potential match outcomes and probabilities | README-described; model implementation unavailable in snapshot |
| Tournament simulation | League table and knockout outcome scenarios | README-described; implementation unavailable in snapshot |
| Knockout pathway | Play-offs, Round of 16, quarter-finals, semi-finals and final | README-described |
| Player analytics | Attacking, performance and defensive metrics | README-described; UI/data model unavailable in snapshot |
| AI match commentary | POST `/api/commentary` endpoint calling Gemini `gemini-2.5-flash` | Server endpoint verified in `server.ts` |
| Firebase configuration | Firebase dependency and configuration/rules files present | Configuration files present; frontend usage cannot be confirmed without source |

## League-phase metrics described

- Points.
- Matches played.
- Wins, draws and losses.
- Goals for and goals against.
- Goal difference.
- Win rate.
- Points per match.
- Home and away performance.

## Team-comparison topics described

- Win percentage.
- Goals scored and conceded.
- Goal difference.
- Points per match.
- Home versus away performance.
- Scoring efficiency.
- Defensive performance.
- Recent form.
- Opponent difficulty.

## Player metrics described

- Goals and assists.
- Shots and shots on target.
- Key passes and goals per 90.
- Minutes, starts and appearances.
- Contribution rate and match rating.
- Tackles, interceptions, clearances, blocks and defensive actions.

## Repository limitation

The checked-in `index.html` references `/src/main.tsx`, but the current repository tree does not contain `src/`. Do not treat this index as a complete inventory of the deployed app until the application source is added and reviewed.
