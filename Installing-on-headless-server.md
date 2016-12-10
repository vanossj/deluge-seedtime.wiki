1. Install the [deluge daemon](http://dev.deluge-torrent.org/wiki/UserGuide/ThinClient#DelugeDaemonSetup)
1. build/download deluge-seedtime plugin
1. [Install manually](http://dev.deluge-torrent.org/wiki/Plugins#InstallingPluginEggs)
  1. Copy the plugin egg to the Deluge [config](http://dev.deluge-torrent.org/wiki/Faq#WheredoesDelugestoreitssettingsconfig) plugins directory
1. Configure seedtime manually
  1. create a `seedtime.conf` file in the [deluge settings folder](http://dev.deluge-torrent.org/wiki/Faq#WheredoesDelugestoreitssettingsconfig)
  1. Copy the below into `seedtime.conf`. Add/Remove/Change the json objects in the filter_list to modify the filters when determining stop time. filter is a regular expression. field is either "tracker" or "label". "stop_time" is in days. "delay_time" is in seconds, its between when the torrent is added and when the seedtime checks the filters to apply the stop time.

There is on special filter, the default filter with that should be at the bottom of the list, keep the filter as .* and field as default, but you can adjust the stop_time.

```
{
  "file": 1, 
  "format": 1
}{
  "filter_list": [
    {
      "filter": "ubuntu", 
      "field": "tracker", 
      "stop_time": 3.0
    }, 
    {
      "filter": "tv", 
      "field": "label", 
      "stop_time": 0.05000000074505806
    }, 
    {
      "filter": ".*", 
      "field": "default", 
      "stop_time": 0.10000000149011612
    }
  ], 
  "delay_time": 60
}
```