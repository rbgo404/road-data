# Road data

Drives and speed breakers uploaded by the [Speed breaker logger](https://github.com/rbgo404/speed-breaker-logger). This repository is private because drive files contain full GPS tracks.

## Layout

| Path | What it holds |
| --- | --- |
| `data/speed-breakers.json` | Every tagged speed breaker from every drive and every phone. This is the file the 50 m alert will read. |
| `data/speed-breakers.csv` | The same list as a table. |
| `data/drives/<drive id>/speed-breakers.csv` | The breakers from one drive. |
| `data/drives/<drive id>/drive.json` | Drive details, the GPS track, and a 7.5 s sensor window around each breaker. |
| `data/drives/<drive id>/sensor-trace.csv.gz` | Every motion sample (about 60 per second) with all axes, GPS filled forward, and breaker flags. |

The logger creates `data/` on the first upload. Each upload is one commit; if two phones upload at once, both sets of breakers are kept.

## Fields in `speed-breakers.json`

| Field | Meaning |
| --- | --- |
| `uid` | Unique id: drive id and tag number |
| `session` | Drive id |
| `time`, `t_epoch_ms` | When the button was pressed |
| `lat`, `lon` | Where the bump happened, corrected for press delay |
| `press_lat`, `press_lon` | Where the button was pressed |
| `press_lag_s`, `moved_m` | How far the bump was before the press, in seconds and metres |
| `peak_vertical_ms2` | Strongest vertical jolt, m/s² |
| `speed_kmh`, `heading_deg` | Speed and direction of travel at the bump |
| `gps_accuracy_m` | GPS accuracy at the time |
| `refined` | `true` when a bump was found in the sensor data |
| `source` | `button` or `key` |

Phone axes in the sensor files: x across the screen, y up the screen, z out of the glass. `a_vertical` and `a_horizontal` have gravity removed and are aligned to the road, so they don't depend on how the phone is mounted.
