Cancel an Action
----------------

From the [Difference from Promise](https://github.com/winterland1989/Action.js/wiki/Difference-from-Promise), we know that when you fire an `Action` with `go` or `_go`, you won't get a new `Action`, but it  does return something, and it turned out the return value of `go` is a very elegant way to deal with cancellable actions. let check the definition of our simple `Action`:

```js
var Action = function(go) {
    this._go = go;
}

var actionFoo = new Action(function(cb) {
    return setTimeout(function(){
        cb('delayed 1s');
    }, 1000);
});
var t = actionFoo._go(function(data){ console.log(data); });
```

What's `t` here? It's the timer id we returned inside the continuation when we construct `actionFoo`! Now we have 1s to consider if we want to cancel it, because after we give `_go` a callback, it's start ticking:

```js
var t = actionFoo._go(function(data){ console.log(data); });
// now if you decide to cancel actionFoo, be quick!
// because after 1s, the setTimeout will fire our callback.

// let cancel it now before too late.
clearTimeout(t);
```

Nice, actually `go` will return the same thing `_go` return too, you can see it from `go`'s definition:

```js
Action.prototype.go = function(cb) {
    return this._go(function(data) {
        if (data instanceof Error) {
            throw data;
        } else {
            if (cb != null) {
                return cb(data);
            } else {
                return data;    
            }
        }
    });
};
```

`go` just want to make sure the `Error` will not be swallowed, and you can skip `cb` if you don't want.

Since every time you call `go` or `_go`, you get the timer id, so you can control multiply fired action with ease:

```js
var t0 = actionFoo.go(function(data){ console.log(data + '0'); });
var t1 = actionFoo.go(function(data){ console.log(data + '1'); });
var t2 = actionFoo.go(function(data){ console.log(data + '2'); });

// cancel whatever the action you want to
clearTimeout(t1);
clearTimeout(t2);
```

This is another huge difference with `Promise`, **cancellation is not a property of an `Action` instance, it's a property of underlining *action* you wrap**. Some action can be cancelled, while some can't. let's take `Action.ajax` as an example:

```js
var xhr = Action.ajax({
    method: 'POST',
    url: 'http://jsonplaceholder.typicode.com/posts',
    data: Action.param({
      what: 3
    })
})
.next(JSON.parse) // all responses are string if no responseType provided
.go(function(data) {
    // use xhr object to obtain response headers
    console.log(xhr.getAllResponseHeaders());
    console.log(data);
});
...
// cancel the request if you want to
xhr.abort()
```

When `Action` produced by `ajax` are fired by `go`, the return `xhr` object are return in sync manner, and we can use `xhr.abort()` to cancel the request because the underline action provide this capability, however if we make a file reading action:

```js
var readFileAction = new Action(
    function(cb){
        return fs.readFile("data.txt", function(err, data){
            if (err) {
                cb(err);
            }else{
                cb(data);
            }
        });
    }
);

var handler = readFileAction.go()
// sadly, fs.readFile doesn't return anything, handler == undefined
```

It's not possible for us to cancel it from javascript level, because the underline action(`fs.readFile`) doesn't have this capability. if we want to add this capability somehow, we must make `fs.readFile` return a handler which have a method like `abort`.

Here's a list of some built-in combinators which return cancellable handlers:

```js
Action.delay // return the timer id

Action.ajax // return the xhr object

Action.jsonp
// return the script object
// script have a property 'callbackName' which is the padding's callback name
// cancel a jsonp request like this:

var script = Action.jsonp({
  url: 'http://jsonplaceholder.typicode.com/posts?' + Action.param({
    userId: 2
  })
}).go(function(data) {
  console.log(script);
  return console.log(data);
});

// clean jsonp's padding function
window[script.callbackName] = undefined;
// remove script element to cancel the jsonp request
document.head.removeChild(script);

Action.freeze
// freeze return a new Action
// but if a frozen Action are fire with `go` or `_go`
// the frozen Action's handler will be returned

Action.join
Action.parallel
Action.race
// return an Array of cancel handlers


Action.retry
Action.repeat
Action.sequence
// return the first action's cancel handlers
```

Use `Action` as a composition tool
----------------------------------

Since the `go` return what the underline action return, we can use `Action` to compose series of sync functions, let's try it out:

```js
Action.wrap(3)
.next(function(x){return x+1;})
.next(function(x){return x*x;})
._go(function(x){return x;})
// 16
```

If you familiar with haskell, you know the trick to extra value from `Cont` monad using `id` function, here we do the same thing, `function(x){return x;}` is the id function in javacript, we use it to extract final value of the whole function chain. Actually you don't have to supply a this callback if you use `go`, because `go` default to this id function when `cb` doesn't exist.

If you want to save the composed function instead of feeding value to it now, you can use `Action.signal`:

```js
var test = Action.signal
.next(function(x){return x+1;})
.next(function(x){return x*x;})
.go()

test(3)
// 16
test(4)
// 25
```

You can read more about signal in [signal and pump](https://github.com/winterland1989/Action.js/wiki/Signal-and-pump).
