Check [bench](https://github.com/winterland1989/Action.js/blob/master/test/bench.coffee) to see what this benchmark does.

```shell
$ coffee test/bench.coffee

Node v0.12.5
OS   darwin
Arch x64
CPU  Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz

Sequence run sync operation 100000 times:

Native
init time:  351ms
total time: 482ms
memory:     rss - 132mb | heapTotal - 114mb | heapUsed - 86mb


Bluebird v2.9.34
init time:  11ms
total time: 48ms
memory:     rss - 136mb | heapTotal - 116mb | heapUsed - 93mb


Action.js v1.0.0
init time:  18ms
total time: 18ms
memory:     rss - 137mb | heapTotal - 117mb | heapUsed - 82mb

Sequence run async operation 1000 times:

Native v2.9.34
init time:  2ms
total time: 1437ms
memory:     rss - 137mb | heapTotal - 117mb | heapUsed - 87mb

Sequence run async operation 1000 times:

Bluebird v2.9.34
init time:  0ms
total time: 1456ms
memory:     rss - 137mb | heapTotal - 117mb | heapUsed - 91mb


Action.js v1.0.0
init time:  0ms
total time: 1407ms
memory:     rss - 137mb | heapTotal - 117mb | heapUsed - 92mb

Node v4.1.1
OS   darwin
Arch x64
CPU  Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz

Sequence run sync operation 100000 times:

Native
init time:  212ms
total time: 304ms
memory:     rss - 107mb | heapTotal - 81mb | heapUsed - 76mb


Bluebird v2.9.34
init time:  26ms
total time: 73ms
memory:     rss - 134mb | heapTotal - 122mb | heapUsed - 95mb


Action.js v1.0.0
init time:  21ms
total time: 21ms
memory:     rss - 150mb | heapTotal - 123mb | heapUsed - 101mb

Sequence run async operation 1000 times:

Native v2.9.34
init time:  0ms
total time: 1436ms
memory:     rss - 150mb | heapTotal - 123mb | heapUsed - 104mb

Sequence run async operation 1000 times:

Bluebird v2.9.34
init time:  1ms
total time: 1445ms
memory:     rss - 151mb | heapTotal - 124mb | heapUsed - 92mb


Action.js v1.0.0
init time:  0ms
total time: 1428ms
memory:     rss - 151mb | heapTotal - 124mb | heapUsed - 93mb
```