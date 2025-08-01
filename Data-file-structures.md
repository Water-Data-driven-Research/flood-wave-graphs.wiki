### `level_groups.json`
- JSON file, with **one value per station** (represented by regional numbers).
  - Water levels **below** this value are considered **low**.
  - Water levels **above** are considered **high**.

### `measurement_data.csv`
- CSV file, with dates in the first column.
- Water level data for stations is placed in columns, with the headers being regional numbers.

### `meta_data.csv`
- CSV file containing **useful information** about stations, such as station names and river distances (in kilometers).

### `null_points.json`
- JSON file containing the **null points** for each station.

### `station_lifetimes.json`
- JSON file containing the **time periods** when each station existed.
  - `Start` is the first date the station existed.
  - `End` is the last date the station existed.