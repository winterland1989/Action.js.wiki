Action.freeze
-------------

After reading [introduction](http://winterland1989.github.io/Action.js) to `Action`, now you must have one question, let's use the example from [FAQ](http://winterland1989.github.io/Action.js/#FAQ) section:

```js
new Action(function(cb){
    readFile('fileA', function(err, data){
        if (err){
            // see how to pass an Error to downstream
            // not reject, not throw, just pass it on, let it go
            cb(err);
        }else{

            cb(data);
        }
    });
})
.go(processOne)
.next(processTwo)
.go()
```

Above code will throw an `Error`, because `go` will not return a new `Action`, thus it will break the chain, but what if we want to fire an `Action` and return a new `Action` so we can continue adding callbacks to the chain? Let's meet the `Action.freeze`:

```js
Action.freeze = function(action) {
    var callbacks, data, pending;
    // a state flag to mark if the action have returned
    pending = true;
    // a variable to hold the action data when action returned
    data = void 0;
    // during pending stage, all callbacks are saved to an Array
    callbacks = [];

    // Let's fire the missle
    action._go(function(_data) {
        var cb, j, len;
        // when this callback are reached
        // we mark the pending flag false save the data, and send data to callbacks
        if (pending) {
            data = _data;
            pending = false;
            for (j = 0, len = callbacks.length; j < len; j++) {
                cb = callbacks[j];
                cb(_data);
            }
            return cb = [];
        }
    });
    // Return a new `Action` immediately
    return new Action(function(cb) {
        if (pending) {
            // during pending stage, we can't give cb the data they want
            // so we save them, wait action returned
            return callbacks.push(cb);
        } else {
            // after pending stage, we already have the data
            // we directly give it to cb
            return cb(data);
        }
    });
};
```

`Action.freeze` fire the `Action` it received, create an new `Action` with two state, during pending stage, if this new `Action` are fired, we save the callbacks without feeding them value, until pending finish and we get the value, then we feed the value to previous callbacks we saved, after pending finished, any further callbacks will be feed the same value.

In another word, `Action.freeze` add `Promise` semantics to an `Action`.

Why not add `Action.prototype.freeze()` so we can chain it, you may ask. The answer is, this's where i think `Promise` went wrong, most of the time we don't need to be that stict, creating internal state and arrays just to throw them away after using, use `Action.freeze` will

+ Encourage user write more lazy code.

+ Make a memorized `Action` explicit.

Action essence
--------------

Skip this part if it puzzles you.

In some FP languages [continuation](https://en.wikipedia.org/wiki/Continuation) are used to express complex control structure, but they are not used to perform implicit parallel computations, consider following haskell values:

```haskell
one :: Int
one = 1

oneCPS :: (Int -> a) -> a
oneCPS f = f 1

oneCPS (+1)
-- 2
```
Everytime we make something with type `(a -> r) -> r` from something with type `a`, this is called [CPS transfrom](https://en.wikipedia.org/wiki/Continuation-passing_style), async function in javascript is exactly the same:

```js
var file = readfileSync('data.txt')

var fileCPS = function(cb){
    readfileSync('data.txt', cb);
}
fileCPS(function(data){
    console.log(data);    
})
```

Now haskell use `ConT` monad to wrap function with `(a -> r) -> r` type, and note how `fmap` and `>>=` words for `ConT`:

```haskell
instance Functor (ContT r m) where
    fmap f m = ContT $ \ c -> runContT m (c . f)

instance Monad (ContT r m) where
    return x = ContT ($ x)
    m >>= k  = ContT $ \ c -> runContT m (\ x -> runContT (k x) c)
```

It's exactly how `Action.prototype.next` deal with a nest `Action`:

```js
Action.prototype._next = function(cb) {
    var self = this;
    return new Action(function(_cb) {
        return self.action(function(data) {
            var _data = cb(data);
            if (_data instanceof Action) {
                return _data._go(_cb);
            } else {
                return _cb(_data);
            }
        });
    });
};
```

We just use `instanceof` to dynamicly decide we want a `fmap` or `>>=`.

Since haskell use light weight thead to deal with parallel IO, the code `oneCPS (+1)` above will not return before `(+1)` finish, but consider above javascript functions:

```js
fileCPS(function(data){
    console.log(data);    
})
```

`fileCPS(...)` returned immediately, without running `console.log` at all, and we only know `console.log` will run sometime later, this is how parallel IO works in javascript, by keep a threading pool in background, a function doesn't have to return when finish.

Certainly this's behavior is simple to understand at first, it create a lot of more problems, while i borrow a lot idea from haskell, some combinators are especially tricky, for example, the `Action.freeze` actually are js version of [call/cc](https://en.wikipedia.org/wiki/Call/cc), since the `(a -> r) -> r` function in javascript are async, `Action.freeze` got a different semantics.

What's that semantics? Oh, it's just `Promise`.
