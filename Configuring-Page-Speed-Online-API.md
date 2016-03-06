The easiest way to set up [automated performance testing](Main Page#Automated_testing) is to use [Google Page Speed Online API](https://code.google.com/apis/pagespeedonline/).

You can use [simple shell script bundled with ShowSlow](https://github.com/sergeychernyshev/showslow/blob/master/automation/pagespeedapi/monitor.sh) to schedule it using cron.

## Getting the key
Get your Google Web Services [API key](https://code.google.com/apis/console/b/0/#access)

Open your config.php file and set ```$pageSpeedOnlineAPIKey``` variable.
```php
$pageSpeedOnlineAPIKey = '<your-code-goes-here>';
```

## Running the tests

To send API calls and import metrics into ShowSlow, just use your favorite tool to open beacon URL:

```
<showslow_base>/beacon/pagespeed/?api&u=<url-you-are-testing>
```

You can do that periodically using a cron-job, but keep in mind API call limits on the API.
