If you are running a [private instance](https://sites.google.com/a/webpagetest.org/docs/private-instances) of [WebPageTest](http://www.webpagetest.org/), you can configure it to send all test data to [your private instance of Show Slow](Installation and configuration).

To do so, you have to set the following configuration parameters in ```/settings/settings.ini``` file

```
; showslow beacon
showslow=http://your.server/path/to/showslow/
beaconRate=100
showslow_key=<your showslow API key>
```

## Parameters
* ```showslow``` - base path to your Show Slow instance (required, enables the beacon)
* ```beaconRate``` - (defaults to 100) percentage of tests to be sent to Show Slow instance (keep it at 100 to send all data)
* ```showslow_key``` - (optional) will be used as a [beacon key](Advanced configuration options#Beacon keys) (if your Show Slow instance limits access to beacons)
