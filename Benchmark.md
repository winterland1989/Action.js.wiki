Check [bench](https://github.com/winterland1989/Action.js/blob/master/test/bench.coffee) to see what this benchmark does.

```shell
$ coffee test/bench.coffee

Node v0.12.5
OS   darwin
Arch x64
CPU  Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz

Sequence run sync operation 100000 times:

Bluebird v2.9.34
init time:  25ms
total time: 56ms
memory:     rss - 58mb | heapTotal - 53mb | heapUsed - 29mb


Action.js v1.0.0
init time:  18ms
total time: 18ms
memory:     rss - 69mb | heapTotal - 53mb | heapUsed - 18mb

Sequence run async operation 1000 times:

Bluebird v2.9.34
init time:  0ms
total time: 1471ms
memory:     rss - 70mb | heapTotal - 53mb | heapUsed - 21mb


Action.js v1.0.0
init time:  0ms
total time: 1395ms
memory:     rss - 70mb | heapTotal - 53mb | heapUsed - 22mb
```