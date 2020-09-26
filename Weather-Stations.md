In contrast to other meteorological data interfaces Meteostat does not use a global data model. Instead, Meteostat provides weather observations and long-term climate statistics for individual weather stations. Understandably, no one knows the identifiers of each and every weather station. Therefore, Meteostat provides a simple interface for querying weather stations using several filters.

## Selecting Nearby Stations
In most cases you will probably want to select a weather station which is located closest to a certain geo location. Doing so is pretty straight-forward:

```python
from meteostat import Stations

# Closest weather station for position
stations = Stations(lat = 50, lon = 8)

# Select one weather station and translate to Python dictionary
station = stations.fetch(limit = 1).to_dict('records')[0]
```

Keep in mind that the `fetch()` method returns a Pandas DataFrame. In most cases it makes sense to specify a `limit` when fetching weather stations.
