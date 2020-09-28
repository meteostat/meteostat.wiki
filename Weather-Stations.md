In contrast to other meteorological data interfaces Meteostat does not use a global data model. Instead, Meteostat provides weather observations and long-term climate statistics for individual weather stations. Understandably, no one knows the identifiers of each and every weather station. Therefore, Meteostat provides a simple interface for querying weather stations using several filters.

## Selecting Weather Stations
Weather stations are selected through the `Stations` class. Optionally, filters can be specified using constructor arguments.

### Physical Distance
In most cases you will probably want to select a weather station which is located closest to a certain geo location. Doing so is pretty straight-forward:

```python
# Import Stations class from Meteostat package
from meteostat import Stations

# Filter by physical distance
stations = Stations(lat = 50, lon = 8)

# Select one weather station and translate to Python dictionary
station = stations.fetch(limit = 1).to_dict('records')[0]

# Print English name of weather station
print(station['name']['en'])
```

`lat` and `lon` are used for specifying latitude and longitude, respectively. Keep in mind that the `fetch()` method returns a Pandas DataFrame. In most cases it makes sense to specify a `limit` when fetching weather stations.

### Country & State
Especially when calculating regional averages it makes sense to filter for administrative regions. Meteostat provides `country` (_ISO 3166-1 alpha-2_ code) and `region` (_ISO-3166-2_ code) filters.