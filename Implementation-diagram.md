![Flood Wave Graph implementation diagram 1 0 (transparent)](https://github.com/user-attachments/assets/3a425687-7d1f-4294-b012-7fa91db0337c)

# Description of classes
## Data handling
The ``DataDownloader`` downloads all necessary data from Google Drive.

Then, the ``DataLoader`` loads the downloaded data.

Then, the ``DataHandler`` preprocesses the data and saves them into the member variables of ``DataInterface``. The member variables are

* ``self.time_series``: pandas DataFrame containing the time series
* ``self.meta``: pandas DataFrame containing regional numbers, station names and kilometers
* ``self.gauges``: list of gauges (regional numbers)
* ``self.station_info``: ``{reg_number_1: {"life_interval": {"start": start_date, "end": end_date}, "null_point": null_point, "level_group": level_group}``

``GeneratedDataLoader`` loads and saves generated files, such as the FWG.

## Graph building
### ``GraphDataGenerator``
* ``find_vertices()``: runs through all time series and finds delta-peaks
* ``find_edges()``: finds edges connecting delta-peaks

Results used to create the graph are saved into the member variables of ``BuildingDataInterface``, while those used to analyze the created graph are saved into the member variables of ``VertexDataInterface``.

### ``GraphBuilder``
* ``build_graph()``: constructs the FWG

Results are saved into the member variables of ``FWGInterface``.

### ``FloodWaveExtractor``
* ``get_flood_waves()``: finds all flood waves in the graph
* ``get_flood_waves_without_equivalence()``: finds all the elements of each flood wave equivalence class

Results are saved into the member variables of ``FloodWaveInterface``.

## Analysis
### Graphical analysis
``FloodMapCreator`` constructs a weighted graph of given river sections, illustrating the number of flood waves between certain gauges.

``PathAnalyzer`` counts flood waves and calculates propagation times between given gauges.

### Statistical analysis
``StatisticalAnalyzer`` collects data and generates either a list or pandas DataFrame of the computed statistics. The statistics are

* flood wave velocities and their moving average
* yearly flood wave data
* low and high water level ratios
* slope data, for which it utilizes an instance of ``SlopeCalculator``