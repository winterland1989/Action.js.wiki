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

Use `Action.js` to run [bluebird's benchmark](https://github.com/winterland1989/bluebird), you can clone it, see what it does and run, note that:

+ bluebird use lots of v8-specific optimizations, take a look at its [promisify](https://github.com/petkaantonov/bluebird/blob/master/src/promisify.js#L124), it's hilarious and open my eye.

+ [Q](https://github.com/kriskowal/q) have some problems with node v4.x, it will run much faster under node v0.12.

```shell
$ ./bench doxbee 
...
results for 10000 parallel executions, 1 ms per I/O op

file                                     time(ms)  memory(MB)
callbacks-baseline.js                         158       32.52
promises-bluebird-generator.js                206       34.69
action-generator.js                           241       48.58
action.js                                     261       62.16
promises-bluebird.js                          280       45.00
promises-tildeio-rsvp.js                      336       69.20
promises-cujojs-when.js                       352       68.14
callbacks-caolan-async-waterfall.js           483       77.49
promises-lvivski-davy.js                      539      110.31
promises-calvinmetcalf-lie.js                 656      150.61
promises-dfilatov-vow.js                      706      142.41
generators-tj-co.js                           846      142.95
promises-ecmascript6-native.js                910      190.35
promises-obvious-kew.js                      1373      265.42
promises-then-promise.js                     1480      212.74
promises-medikoo-deferred.js                 2266      192.01
observables-pozadi-kefir.js                  2677      163.92
observables-Reactive-Extensions-RxJS.js      2892      283.28
promises-kriskowal-q.js                     11610      823.06

Platform info:
Darwin 14.5.0 x64
Node.JS 4.2.1
V8 4.5.103.35
Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz × 8

$ ./bench doxbee-errors
...
results for 10000 parallel executions, 1 ms per I/O op
Likelihood of rejection: 0.1

file                                 time(ms)  memory(MB)
callbacks-baseline.js                     189       32.75
action-generator.js                       219       48.70
promises-bluebird-generator.js            243       32.43
action.js                                 258       61.57
promises-bluebird.js                      350       54.14
promises-cujojs-when.js                   390       71.05
promises-tildeio-rsvp.js                  402       76.92
callbacks-caolan-async-waterfall.js       475       77.56
promises-dfilatov-vow.js                  640      148.54
promises-obvious-kew.js                  1267      264.66
promises-then-promise.js                 1382      216.29
promises-kriskowal-q.js                 23461      895.44
promises-medikoo-deferred.js              OOM         OOM

Platform info:
Darwin 14.5.0 x64
Node.JS 4.2.1
V8 4.5.103.35
Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz × 8
```