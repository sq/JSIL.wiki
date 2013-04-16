JavaScript performance is terrifying and unpredictable. If you want things to run fast, you'll need a dowsing rod, but these test cases might help:

* [Object.defineProperty versus regular property assignment](http://jsperf.com/defineproperty-vs-regular-property) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=772334)
* [Performance hit for initializing properties in different orders in your constructor (Hidden Classes)](http://jsperf.com/hidden-classes/5)
* [Deeply nested prototype chains](http://jsperf.com/deeply-nested-prototypes)
* [String concatenation versus array.join](http://jsperf.com/append-string-vs-join-array/6)
* [Truncating numbers](http://jsperf.com/flooring-a-number) (ed:Oscar Campbell: I looked at this benchmark  (haven't checked the others), and the test is formulated as _if (expr) throw "Error";_ - the test-part will most likely consume a great deal of the time. I'd suggest unrolling the test 10X and making ONE assert. This test is not reliable)
* [Object.create vs new](http://jsperf.com/new-vs-object-create/6) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=782906)
* [Closures versus globals (and const)](http://jsperf.com/const-vs-var-in-closures) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=610296)
* [Deeply nested property fetches](http://jsperf.com/deeply-nested-property-fetches/3) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=772329)
* [Try blocks deoptimizing functions](http://jsperf.com/try-block-deoptimization) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=782909)
* [Inconsistent hidden classes deoptimizing functions](http://jsperf.com/function-hidden-classes)
* [Code duplication = faster JS](http://jsperf.com/code-duplication-is-faster)
* [Properties are much slower than functions](http://jsperf.com/property-overhead) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=782913)
* [Variable access performance (global vs local vs object member)](http://jsperf.com/variable-access-performance)
* [Faster integer arithmetic with type hints](http://jsperf.com/emscripten-sum/5)
* [Constructing a string from a stream of codepoints](http://jsperf.com/function-apply-array-performance/2) [![Mozilla Bug Report](https://bugzilla.mozilla.org/favicon.ico)](https://bugzilla.mozilla.org/show_bug.cgi?id=860574)

## Performance minutiae

### Most JS runtimes

* Wrapping integer arithmetic expressions in <tt>( ) | 0</tt> allows the runtime to be sure that you're doing integer arithmetic instead of floating-point arithmetic. This allows it to avoid checking for overflow and produce faster code in many cases.
* See http://people.mozilla.com/~dmandelin/KnowYourEngines_Velocity2011.pdf for performance guidance for various JS engines (note: somewhat outdated)

### SpiderMonkey/TraceMonkey/IonMonkey/JaegerMonkey (Mozilla Firefox)

* [Inlining will not occur if the number of arguments](http://dxr.mozilla.org/mozilla-central/js/src/jsanalyze.h#l885) passed to a function does not precisely match the number of formal arguments in the argument list of the function expression. In addition to this, passing less arguments to a function than are in the argument list causes a performance hit due to the unspecified arguments having to be filled in with 'undefined'.
* Functions created using <tt>new Function</tt> are treated as 'non compile-and-go', which disables certain optimizations that would normally apply if they had been declared in a script file loaded normally.
* Code loaded using <tt>eval</tt> suffers various performance penalties compared to code loaded via a script file or evaluated using <tt>new Function</tt>.
* Functions fall into two categories, roughly described as 'singleton' and 'non-singleton'. A function in the 'singleton' category is eligible for a much larger set of optimizations and if your functions are non-singletons they will typically perform much worse. Many rules govern whether a function can be a singleton, but one good rule of thumb is that a function must be a function statement (not an expression passed as an argument) and that if the function is defined inside another function, the outer function must be an IIFE (immediately invoked function expression) and not a function being passed as an argument or stored in a variable. Setting <tt>INFERFLAGS=result</tt> in a recent build of the spidermonkey JS shell can give you insight into this (singleton functions are wrapped in <tt>&lt; &gt;</tt> while non-singletons are wrapped in <tt>[ ]</tt>)
* Functions containing <tt>try { } finally { }</tt> are run by the interpreter (and never optimized).
* Any array instance that isn't initialized sequentially, or has non-indexed properties, gets deoptimized to a regular old Object (hash table). This includes adding a named property to an array after initializing it normally.

Advice based on the [Type Inference paper](http://rfrn.org/~shu/drafts/ti.pdf), may no longer be accurate:

Local variables fall into three categories with decreasing performance characteristics:
* The best kind of local variable is always the same type (all objects count as one type). Unfortunately, this includes the initial value, so <tt>var x; x = null;</tt> is slower than <tt>var x = null</tt>. If possible, strive to ensure that all variables used for numeric computation are of this type. Note that in many cases the optimizer will be able to convert the first slow example statement into the faster one - but in more complex functions it may not be able to do so.
* The second best kind is, well, to quote the paper: " either strings or objects (but not both), and also at most one of the undefined, null, or a boolean value. "
* The rest fall into the worst category and are even more expensive than the first two.

### V8 (Google Chrome)

* Compiled code produced by the V8 JIT lives on the JavaScript heap and as a result, if your functions are re-jitted or deoptimized, this can increase the amount of garbage on the heap (and possibly trigger collections?)
* See http://www.youtube.com/watch?v=XAqIpGU8ZZk and http://www.youtube.com/watch?v=UJPdhx5zTaw for various tips
* Any array instance that is not sequentially initialized may end up as a 'sparse array', which is basically a hash table. Whether or not this happens is based on some heuristics based on the size of the array and its capacity. (Note that named properties can live in an array, unlike SpiderMonkey)
* [This page](http://www.chromium.org/developers/how-tos/run-chromium-with-flags/) describes how to pass flags to the V8 runtime when starting chrome. There are some flags you can pass to cause the V8 runtime to tell you when it fails to optimize a function. Unfortunately, these do not seem to be documented on the wiki, so see the below blog post...
* [This series of blog posts](http://floitsch.blogspot.com/2012/03/optimizing-for-v8-introduction.html) goes into depth on various V8 performance gotchas and describes how to diagnose some of the problems.
* V8 cannot represent integers larger than 31 bits as an integer (they get promoted to floats).
* Floating-point values are almost universally stored in the heap by V8 (which means each one is an allocation).
* Any function containing a <tt>try { }</tt> block is never optimized (regardless of whether it has any <tt>catch</tt> or <tt>finally</tt> blocks).
* Functions that are too long (including comments and newlines/whitespace) are not inlined and may not be optimized.
* Long-lived closures can hold onto variables from outer scopes that they never use, keeping them alive as garbage. To address this, set any outer scope variables you don't intend to use in the closure to <tt>null</tt> or <tt>undefined</tt>.
* Calling functions with different hidden classes from a single call site will deoptimize the call site. Setting/removing properties on a function instance (like <tt>debugName</tt>, <tt>displayName</tt>, or <tt>toString</tt>) will cause its hidden class to diverge from built-in functions. Some built-in functions like the result of <tt>.bind()</tt> also have different classes from normal functions. Strict mode functions have different hidden classes from non-strict functions. See [this example](http://jsperf.com/function-hidden-classes).

### Chakra (Internet Explorer 9+)

See http://msdn.microsoft.com/en-us/library/windows/apps/hh781219.aspx.

## Vaguely useful profiling tools

### Mozilla Firefox

* [SPS](https://developer.mozilla.org/en/Performance/Profiling_with_the_Built-in_Profiler): A sampling profiler that can record mixed native/JavaScript stacks so you can see why a particular JS function is slow. Lets you share profiles on the web with other people! Amazing! Default accuracy is somewhat low, but you can adjust the sampling rate and recording size in about:config.
* [JIT Inspector](https://addons.mozilla.org/en-US/firefox/addon/jit-inspector/): Tells you various things about what the SpiderMonkey JIT believes about your code (and to an extent, how it is performing). Completely inscrutable unless you read [this PDF](http://rfrn.org/~shu/drafts/ti.pdf), at which point it is only partially inscrutable. Also, doesn't display actual numbers anywhere or let you save profiles... **Activating this deoptimizes your JS!**
* [Firebug](http://getfirebug.com/): If you can get the profiler to work instead of crashing the browser entirely, apparently it's pretty good. I've never gotten it to work.

### Google Chrome

* [Web Inspector's Profiles tab](https://developers.google.com/chrome-developer-tools/docs/profiles): This is a sampling profiler with poor accuracy that often omits entire native call paths from your profiles, so the data is often a lie. **Simply opening the Web Inspector deoptimizes your JS, and activating the profiler double-deoptimizes it.**
* [chrome://tracing/](chrome://tracing/): You can instrument your JS to show up here via console.time/console.timeEnd. Can only trace a few seconds at a time, but is fairly accurate. You can save/load traces.
* [WebGL Inspector](http://benvanik.github.com/WebGL-Inspector/): Let's pretend for a moment that WebGL performance is JS performance, since it sort of is. WebGL inspector gives you pretty accurate timings and recordings for your WebGL calls, so you can combine it with the built-in profiler to understand why your renderer is 50x slower than the one you wrote in Python.