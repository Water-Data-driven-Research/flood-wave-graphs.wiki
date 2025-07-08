

# Description of classes
## Data handling
The ``DataDownloader`` downloads all necessary data from Google Drive.

Then, the ``DataLoader`` loads the downloaded data.

Then, the ``FloodWaveData`` preprocesses the data and saves them into the member variables of ``DataInterface``. The member variables are

* ``self.time_series``: pandas DataFrame containing the time series
* ``self.meta``: pandas DataFrame containing station names and regional numbers
* ``self.gauges``: list of gauges
* ``self.null_points``: dictionary, the keys are the regional numbers and the values are the null points

## Graph building

## Analysis