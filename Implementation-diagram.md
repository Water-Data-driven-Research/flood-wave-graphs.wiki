![Flood Wave Graph implementation diagram](https://github.com/user-attachments/assets/d98a611f-c69d-4f32-93be-125b14f372f3)

# Description of classes
## Data handling
The ``DataDownloader`` downloads all necessary data from Google Drive by inheriting its core functionality from `DataDownloaderBase`.

Then, the ``DataLoader`` loads the downloaded data.

Then, the ``DataHandler`` preprocesses the data and saves them into the member variables of ``DataInterface``. The member variables are

* ``self.time_series``: pandas DataFrame containing the time series
* ``self.meta``: pandas DataFrame containing regional numbers, station names and kilometers
* ``self.gauges``: list of gauges (regional numbers)
* ``self.station_info``: ``{reg_number_1: {"life_interval": {"start": start_date, "end": end_date}, "null_point": null_point, "level_group": level_group}, ...}``

``GeneratedDataLoader`` loads and saves generated files, such as the FWG.

## Graph building
### ``GraphBuilder``
We first instantiate and run the following classes:
* ``DeltaPeakFinder``: runs through all time series and finds delta-peaks
* ``EdgeFinder``: finds edges connecting delta-peaks

Intermediate vertex data is saved into the member variables of ``VertexDataInterface``, while edges are saved into the member variable of ``EdgeInterface``.

Then, we construct the graph in ``build_graph()`` and save it into the member variable of ``FWGInterface``.

## Graph manipulation
### ``FloodWaveExtractor``
* ``get_flood_waves()``: finds all flood waves in the graph, with options for taking equivalence into account
* ``build_wave_graph()``: creates a graph object from found waves for visualization purposes

Results are saved into the member variables of ``FloodWaveInterface``.

``FWGFilter`` allows for temporal and spacial filtering of the FWG.

``FloodWaveFilter`` provides means to find filtered flood waves.

## Analysis
### Graphical analysis
``ReducedFWGCreator`` constructs a graph between river sections called a reduced flood wave graph. The river sections are defined by boundary stations (stations between which the river section runs). The reduced flood wave graph is a flood wave graph which contains only those flood waves that make it all the way from one boundary station to a neighboring boundary station, for all neighboring boundary stations.

``PathAnalyzer`` counts flood waves and calculates propagation times between given gauges.

### Statistical analysis
``StatisticalAnalyzer`` instantiates the required analysis classes:
- ``FloodWaveAnalyzer``: readies data related to flood waves in general
- ``HighWaterLevelAnalyzer``: deals with the analysis of high waver level flood waves
- ``SlopeAnalyzer``: calculates statistics of slope values

``StatCalculator`` is responsible for the resampling of data and the calculation of basic statistics.

# Changelog
- Renamed `FloodMapCreator` to `ReducedFWGCreator`, and updated its description ([#75](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/75))
- Added separate classes for each analysis type ([#45](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/45))
- Added class for general flood wave filtering purposes ([#22](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/22))
- Added graph filtering capabilities ([#20](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/20))
- Moved wave extraction to separate module ([#20](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/20))
- Reworked data downloading process to accommodate other files ([#31](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/31))
- United graph data generation and graph building responsibilities ([#10](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/10))
- Moved finding delta-peaks and edges to separate classes ([#10](https://github.com/Water-Data-driven-Research/flood-wave-graphs/issues/10))