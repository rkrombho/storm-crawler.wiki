This document describes all confguration paramaters that infleuence the behaviour of the crawler and all its components.

# Main configuration
The main configuration file of the storm-crawler is expected to be in YAML format and can be passed as a command-line argument as `-conf <path_to_your_config>` to the Java call that calls your Topology (which holds your `main` method).

In local mode if you want to use Maven to compile & run the out-of-the-box `CrawlTopology` this is achived by the following Maven call:
```bash
cd core
mvn clean compile exec:java -Dstorm.topology=com.digitalpebble.storm.crawler.CrawlTopology -Dexec.args="-conf crawler-conf.yaml -local"
```
While deploying on a production Storm cluster this would look something like this:
```bash
storm jar path/to/allmycode.jar org.me.MyCrawlTopology -conf my-crawler-conf.yaml
```
Passing this parameter is **mandatory**.
A sample configuration file can be found [here](https://github.com/rkrombho/storm-crawler/blob/master/core/crawler-conf.yaml).

## Configuration options
The following table describes all available configuration options and their default values.
If one of the keys is not present in your YAML configurat, the default value will be taken.

| key                                   | default value     | description                            |
|---------------------------------------|-------------------|----------------------------------------|
| fetcher.max.crawl.delay               | `30`              | The maximum number in seconds that will be accepted by [Crawl-delay](http://en.wikipedia.org/wiki/Robots_exclusion_standard#Crawl-delay_directive) directives in robots.txt files. If a page's robots.txt has a higher value than this, the tuple is emitted to the Status Stream as an ERROR  |
| fetcher.queue.mode                   | `byHost`            | Possible values are: `byHost`, `byDomain`, `byIP`. This parameter influences how FetchQueues are grouped. This mode is applied to the URL that is emitted by your Spout and URLs are grouped accordingly. This has influence on caching of robots.txt, thread counts and much more (see below)|
| fetcher.threads.per.queue            | `1`                 | The default number of threads per queue. This can be overwritten for specific hosts/domains/IPs. See                             |
| fetcher.maxThreads.<host/domain/ip>  | `fetcher.threads.per.queue` | Overwrites the default value of `fetcher.threads.per.queue`. This is very useful if you have domains/hosts/IPs that you want to crawl more intensively (e.g. because they many URLs emitted by your Spout |