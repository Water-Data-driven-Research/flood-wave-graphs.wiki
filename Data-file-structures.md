### `meta_data.csv`
- CSV file containing **useful information** about stations, such as station names, regional numbers and river distances (in kilometers).

```
﻿reg_number;station_name;river;h_table;river_km
744.3;Tiszaújlak;Tisza;h_tiszaujlak;744.3
705.7;Tivadar;Tisza;h_tivadar;705.7
...
```

### `null_points.json`
- JSON file containing the **null points** for each station.

```
{
  "744.3": 115.3,
  "705.7": 105.4,
  ...
}
```

### `station_lifetimes.json`
- JSON file containing the **time periods** when each station existed:
  - `Start` is the first date the station existed.
  - `End` is the last date the station existed.

```
{
  "744.3": {"start":  "1876-01-01", "end": "2019-12-31"},
  "705.7": {"start":  "1877-01-01", "end": "2019-12-31"},
  ...
}
```

### `level_groups.json`
- JSON file, with **one value per station**:
  - Water levels **below** this value are considered **low**.
  - Water levels **above** are considered **high**.

```
{
  "744.3": 220,
  "705.7": 570,
  ...
}
```

### `measurement_data.csv`
- CSV file, with dates in the first column.
- Water level data for stations is placed in their respective columns.

```
Date,744.3,705.7,684.45,650.8, ...
1876-01-01,26,,208,95, ...
1876-01-02,26,,195,76, ...
...
```