# Daily Roster pipeline report

Generated: 2027-01-02T07:45:58.771596+00:00

## Pipeline health

- Runs recorded: 1
- Successful runs: 1
- Latest completed run: 2027-01-01 23:45:56.575281-08:00
- Source snapshots: 2
- Source records: 500
- Latest source capture: 2027-01-01 23:44:00-08:00
- Mean identity confidence: 1.0
- Quarantined identity events: 0
- Current player pool: 248
- Scheduled puzzles: 365
- Dataset version: `cfe71cc4318aa06f`
- Latest runtime (seconds): 18.5215
- Warehouse schema version: 1

## Latest successful run

| Metric | Count |
|---|---:|
| Records fetched | 500 |
| Records added | 250 |
| Records updated | 2 |
| Records unchanged | 248 |
| Duplicates removed | 0 |
| Unresolved identities | 0 |
| Quarantined records | 0 |
| dbt tests passed | 44 |
| dbt tests failed | 0 |

## Source freshness

| Source | Latest capture | Effective date | Snapshots | Records |
|---|---|---|---:|---:|
| stored_daily_roster_fixture | 2027-01-01 23:44:00-08:00 | 2027-01-01 | 2 | 500 |

## Identity resolution confidence

| Match method | Status | Records | Mean confidence |
|---|---|---:|---:|
| new_source_identity | accepted | 250 | 1.0 |
| source_id | accepted | 250 | 1.0 |

## Roster changes by season

| Season | Membership versions | Closed versions |
|---|---:|---:|
| 2026-27 | 282 | 32 |

## Rating changes over time

| Effective date | Rating versions | Mean rating | Changed ratings |
|---|---:|---:|---:|
| 2026-08-14 | 250 | 80.67 | 0 |
| 2027-01-01 | 103 | 76.09 | 0 |

## Players by team

| Team | Players |
|---|---:|
| Washington Wizards | 12 |
| Chicago Bulls | 11 |
| Atlanta Hawks | 10 |
| Dallas Mavericks | 10 |
| Houston Rockets | 10 |
| Indiana Pacers | 10 |
| Los Angeles Lakers | 10 |
| New York Knicks | 10 |
| Philadelphia 76ers | 10 |
| Portland Trail Blazers | 10 |
| Utah Jazz | 10 |
| Denver Nuggets | 9 |
| New Orleans Pelicans | 9 |
| Oklahoma City Thunder | 9 |
| Orlando Magic | 9 |
| San Antonio Spurs | 9 |
| Boston Celtics | 8 |
| Detroit Pistons | 8 |
| Miami Heat | 8 |
| Milwaukee Bucks | 8 |
| Charlotte Hornets | 7 |
| LA Clippers | 7 |
| Memphis Grizzlies | 7 |
| Phoenix Suns | 7 |
| Minnesota Timberwolves | 6 |
| Toronto Raptors | 6 |
| Brooklyn Nets | 5 |
| Cleveland Cavaliers | 5 |
| Sacramento Kings | 5 |
| Golden State Warriors | 3 |

## Players by country

| Country | Players |
|---|---:|
| USA | 199 |
| Canada | 11 |
| Germany | 4 |
| Australia | 3 |
| Cameroon | 3 |
| France | 3 |
| Bahamas | 2 |
| Georgia | 2 |
| Nigeria | 2 |
| Serbia | 2 |
| Switzerland | 2 |
| Austria | 1 |
| Belgium | 1 |
| Bosnia & Herzegovina | 1 |
| Finland | 1 |
| Greece | 1 |
| Israel | 1 |
| Japan | 1 |
| Latvia | 1 |
| Lithuania | 1 |
| Montenegro | 1 |
| New Zealand | 1 |
| Slovenia | 1 |
| Spain | 1 |
| Turkey | 1 |
| United Kingdom | 1 |

## Players by position

| Position | Players |
|---|---:|
| Guard | 67 |
| Guard / Forward | 58 |
| Forward | 53 |
| Forward / Center | 37 |
| Center | 33 |

## Daily puzzle coverage

- First scheduled date: 2026-10-25
- Last scheduled date: 2027-10-24
- Scheduled dates: 365
- Distinct featured players: 195

This report is generated from DuckDB only after dbt tests and the application test suite pass.
