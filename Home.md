Show Slow was an open source tool that helped monitor various website performance [[metrics]] over time.

!!! **This project is obsolete and is no longer maintained** !!!

For tracking of synthetic metrics we suggest checking out https://github.com/sitespeedio which is actively developed and maintained.

However if your goal is to track metrics, we suggest using Real User Measurement (RUM) tools instead, check out https://github.com/akamai/boomerang library which power most if not all commercial tools like that.


***

ShowSlow captures the results of [YSlow](http://yslow.org/) rankings and similar performance metrics from [other tools](#configuring-tools) like [WebPageTest](https://www.webpagetest.org/) and graphs them, to help you understand how various changes to your site affect its performance.

## DEMO
**>>> Demo site is discontinued as of June 1, 2017 - please install your own instance <<<**

## Open Source project
This project is managed here on GitHub

* [Download release packages](https://github.com/sergeychernyshev/showslow/releases)
* [Issue tracker](https://github.com/sergeychernyshev/showslow/issues)
* [Source code](https://github.com/sergeychernyshev/showslow)

## ShowSlow Installation and configuration
* [[Installation and configuration]] instructions
* [[Advanced configuration options]]

### Upgrading existing instance
* [[Upgrading existing instance]]

## Automated testing
To have your ShowSlow instance collect data automatically for URLs entered by users, you need to configure your tools and use [automation scripts](https://github.com/sergeychernyshev/showslow/tree/master/automation) to run them on periodically (using ```cron```, for example).

To get a list of URLs in the instance call ```http://www.example.com/showslow/monitor.php``` page and to get a list of URLs that do not have any data collected yet (for more frequent monitoring), call ```http://www.example.com/showslow/monitor.php?new```

### Configuring Tools
* [[Configuring YSlow]]
* [[Configuring Page Speed Online API]]
* [[Configuring WebPageTest]]
* [[Configuring NetExport]]

## Community
You can ask questions and open a tickets in our issue tracker https://github.com/sergeychernyshev/showslow/issues

### Contributing
You can contribute by:
* installing Show Slow and [submitting issues](https://github.com/sergeychernyshev/showslow/issues)
* adding features or fixing [bugs](https://github.com/sergeychernyshev/showslow/issues) and [[Submitting code|sending pull requests]]
* by writing a good article in your blog about your experience using Show Slow or some particular problem it helped you solve
* designers can contribute good design
* business people can contribute by asking their tech teams to use Show Slow

## Editing these pages
If you see some error or typo on this site, just click edit at the top and fix it - it's a [wiki](http://en.wikipedia.org/wiki/Wiki)

Same goes for documentation omissions or any other useful information about the project.