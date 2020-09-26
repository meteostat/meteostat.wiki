Meteostat is an open initiative that relies on volunteers who are willing to improve and extend our interfaces and services. New contributions to the library are highly appreciated. Before opening a PR for major additions or changes, please discuss the expected implementation by [creating an issue](https://github.com/meteostat/meteostat-python/issues/new).

## Testing
Firstly, we need to install the Meteostat Python package in our local environment. Then we can run our unit tests:

```
sudo -H python3 -m pip install . -U && python3 -m unittest discover
```