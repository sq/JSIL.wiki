JavaScript performance is terrifying and unpredictable. If you want things to run fast, you'll need a dowsing rod, but these test cases might help:

* [Object.defineProperty versus regular property assignment](http://jsperf.com/defineproperty-vs-regular-property)
* [Performance hit for initializing properties in different orders in your constructor (Hidden Classes)](http://jsperf.com/hidden-classes/5)
* [Deeply nested prototype chains](http://jsperf.com/deeply-nested-prototypes)
* [String concatenation versus array.join](http://jsperf.com/append-string-vs-join-array/6)
* [Truncating numbers](http://jsperf.com/flooring-a-number)
* [Object.create vs new](http://jsperf.com/new-vs-object-create/6)

## Performance minutiae for individual JS runtimes

### SpiderMonkey/TraceMonkey/IonMonkey/JaegerMonkey (Mozilla Firefox)

* Functions containing try/finally are run by the interpreter.

### V8 (Google Chrome)

* See http://www.youtube.com/watch?v=XAqIpGU8ZZk for various tips
* V8 cannot represent integers larger than 31 bits as an integer (they get promoted to floats).
* Floating-point values are almost universally stored in the heap by V8 (which means each one is an allocation).
* Any function containing a try/catch or try/finally is not optimized.
* Functions that are too long (including comments and newlines/whitespace) are not inlined and may not be optimized.