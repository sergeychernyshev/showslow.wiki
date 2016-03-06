Show Slow is an open source tool that helps monitor various website performance [[metrics]] over time. It captures the results of [YSlow](http://yslow.org/) and [WebPageTest](http://www.webpagetest.org/) rankings and graphs them, to help you understand how various changes to your site affect its performance.

## DEMO
[ShowSlow.com](http://www.ShowSlow.com) is a demonstration site that continuously measures the performance of a few reference web pages. It also allows for public metrics reporting.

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
You can ask questions and discuss ShowSlow in our group http://groups.google.com/group/showslow and if you have an issue, just open a ticket https://github.com/sergeychernyshev/showslow/issues

### Contributing
You can contribute by:
* installing Show Slow and [sharing your experience or problems](http://groups.google.com/group/showslow)
* submitting [bugs and feature requests](https://github.com/sergeychernyshev/showslow/issues)
* adding features or fixing [bugs](https://github.com/sergeychernyshev/showslow/issues) and [[Submitting code|sending pull requests]]
* by writing a good article in your blog about your experience using Show Slow or some particular problem it helped you solve
* designers can contribute good design
* business people can contribute by asking their tech teams to use Show Slow

## Editing these pages
If you see some error or typo on this site, just click edit at the top and fix it - it's a [wiki](http://en.wikipedia.org/wiki/Wiki)

Same goes for documentation omissions or any other useful information about the project.

## Development blog
You can track ShowSlow progress in the blog:
* [ShowSlow blog](http://www.showslow.com/blog/) ([RSS](http://feeds.showslow.com/ShowSlowBlog))