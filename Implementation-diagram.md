

# Description of classes
## Data handling
The ``DataDownloader`` downloads all necessary data from Google Drive.

Then, the ``DataLoader`` loads the downloaded data.

Then, the ``FloodWaveData`` preprocesses the data and saves them into the member variables of ``DataInterface``. The member variables are

* ``self.time_series``: pandas DataFrame containing the time series
* ``self.meta``: pandas DataFrame containing regional numbers, station names and kilometers
* ``self.gauges``: list of gauges (regional numbers)
* ``self.station_info``: ``{reg_number_1: {"life_interval": {"start": start_date, "end": end_date}, "null_point": null_point, "level_group": level_group}``

``GeneratedDataLoader`` loads and saves generated pickle files, such as the Flood Wave Graph.

## Graph building
### ``GraphPreparer``
* ``find_vertices()``: runs through all time series and finds delta-peaks
* ``find_edges()``: finds edges connecting delta-peaks

Results are saved into the member variables of ``PreparerDataInterface``.

### ``GraphBuilder``
* ``build_graph()``: creates the graph components

Results are saved into the member variables of ``BuilderDataInterface``.

### ``GraphManipulator``
* ``compose_graph()``: creates the Flood Wave Graph from components

Results are saved into the member variables of ``GraphInterface``.

## Analysis