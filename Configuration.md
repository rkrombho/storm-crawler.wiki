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
The following tables describes all available configuration options and their default values.
If one of the keys is not present in your YAML file, the default value will be taken.

### FetcherBolt

| key                    | default value | description                            |
|------------------------|---------------|----------------------------------------|
| fetcher.max.crawl.delay| `30`          | The maximum number in seconds that will be accepted by [Crawl-delay](http://en.wikipedia.org/wiki/Robots_exclusion_standard#Crawl-delay_directive) directives in robots.txt files. If a page's robots.txt has a higher value than this, the tuple is emitted to the [StatusStream ](https://github.com/DigitalPebble/storm-crawler/wiki/statusStream) as an ERROR  |
| fetcher.queue.mode     | `byHost`      | Possible values are: `byHost`, `byDomain`, `byIP`. This parameter influences how FetchQueues are grouped. This mode is applied to the URL that is emitted by your Spout and URLs are grouped accordingly. This has influence on caching of robots.txt, thread counts and much more (see below)|
| fetcher.threads.per.queue| `1`         | The default number of threads per queue. This can be overwritten for specific hosts/domains/IPs. See below |
| fetcher.maxThreads._host/domain/ip_  | `fetcher.threads.per.queue` | Overwrites the default value of `fetcher.threads.per.queue`. This is very useful if you have domains/hosts/IPs that you want to crawl more intensively (e.g. because they a lot of URLs emitted by your Spout |
| fetcher.server.delay   | `1`           | Defines delay between crawls in the same queue of no [Craw-delay](http://en.wikipedia.org/wiki/Robots_exclusion_standard#Crawl-delay_directive) us defines for this URL in the pages robots.txt. **Note:** For multi-threaded queues neither this value nor the one from the robots.txt will be honored. See `fetcher.server.min.delay`.|
| fetcher.server.min.delay| `0`          | _???_ Defines the delay between crawls in the same queue if a queue has > 1 thread. The Crawl-delay  declared in the robots.txt is ignored in this case and this value is taken. |
| fetcher.threads.number | `10`          | The number of threads that fetch pages from all queues concurrently. This threads does the actual work of downloading the page. Increase this to get more throughput at a cost of higher network, CPU and memory utilisation |
| urlfilters.config.file| `urlfilters.json`| JSON file that declares URLFilters. This file has to be present inside the classpath. The default file can be found [here](https://github.com/rkrombho/storm-crawler/blob/master/core/src/main/resources/urlfilters.json). This File will be taken if nothing is specified by the user. See also [URLFilters](https://github.com/DigitalPebble/storm-crawler/wiki/URLFilters) |
| redirections.allowed   | `true`        | If URL redirects are allowed or not. If set to true, the crawler will emit the targeted URL in the [StatusStream](https://github.com/DigitalPebble/storm-crawler/wiki/statusStream) with the status DISCOVERED |

### IndexerBolt
| key                    | default value | description                            |
|------------------------|---------------|----------------------------------------|
| stormcrawler.indexer.class | -         | A sub-class of `AbstractIndexerBolt`. Examples: [StdOut](https://github.com/DigitalPebble/storm-crawler/blob/master/core/src/main/java/com/digitalpebble/storm/crawler/indexing/StdOutIndexer.java), [ElasticSearch](https://github.com/DigitalPebble/storm-crawler/blob/master/external/src/main/java/com/digitalpebble/storm/crawler/elasticsearch/bolt/IndexerBolt.java). This class is meant to persist the outcome of your crawling process. It receives touples enriched with Metadata (with all information gathered by previous Bolts)|