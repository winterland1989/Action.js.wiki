Check [bench](https://github.com/winterland1989/Action.js/blob/master/test/bench.coffee) to see what this benchmark does.

```shell
$ coffee test/bench.coffee

Node v0.12.5
OS   darwin
Arch x64
CPU  Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz

Sequence run sync operation 100000 times:

Native
init time:  324ms
total time: 458ms
memory:     rss - 133mb | heapTotal - 114mb | heapUsed - 92mb


Bluebird v2.9.34
init time:  9ms
total time: 45ms
memory:     rss - 133mb | heapTotal - 114mb | heapUsed - 93mb


Action.js v1.0.0
init time:  15ms
total time: 15ms
memory:     rss - 134mb | heapTotal - 114mb | heapUsed - 82mb

Sequence run async operation 1000 times:

Native v2.9.34
init time:  1ms
total time: 1300ms
memory:     rss - 134mb | heapTotal - 115mb | heapUsed - 86mb


Bluebird v2.9.34
init time:  1ms
total time: 1318ms
memory:     rss - 134mb | heapTotal - 115mb | heapUsed - 91mb


Action.js v1.0.0
init time:  0ms
total time: 1281ms
memory:     rss - 134mb | heapTotal - 115mb | heapUsed - 92mb
```