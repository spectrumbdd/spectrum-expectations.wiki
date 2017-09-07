Here are a collection of thoughts and ideas about the design of this library.

## `expect()` as main entry point
I like the idea of using `expect()` as a main entry point.
- It's how RSpec, Jasmine, Chai, Jest, et. al. express their assertions, so it fits in nicely with Spectrum.
- `assertThat` and `assertWhatever*` are already way overloaded in the Java world. Wait, which one did I import?

## Split the difference between Hamcrest and AssertJ matchers

Hamcrest matchers...
- are really flexible and composable. Can even combine with `and`, `or`, `all`, etc. 👍 
- are pretty simple to customize. Just write a `BaseMatcher` subclass and a helper function. 👍 
- can be hard to read `assertThat(foo, is(equalToIgnoringCase("bar"))` 👎

AssertJ matchers...
- are easy to discover with auto-complete, since they're just simple methods `assertThat(thing).isCool()` 👍 
- offer multiple competing ways to do custom matchers (`Condition` vs Assertion subclass). These use different APIs too: `assertThat(thing).isCool()` vs `assertThat(thing).has(cool())` 👎 
- make imports confusing, since which matchers you get are keyed off which version of `assertThat` you import. 👎 

So what about...
- remove some of the cruft from the Hamcrest API, since we're now in 2017
- make it stupid-easy to write a matcher (maybe even with a one-line lambda)
- allow extensibility similar to RSpec by passing matchers into a fluent `.to(something())` or `not.to(something())` API
- not sure whether to support assertion chaining like AssertJ.

## Syntax sketches (just ideas, not implemented)

```java
expect(foo).to(equal(false));
expect(foo).not.to(equal(true));
expect(() -> obj.doSomething()).to(raise(DoSomethingException.class));
expect(obj::doSomething).to(raise(DoSomethingException.class));

expect(foo).to(equal("bar")).or(equal("baz"));
expect(foo).to(contain("hello world")).and.not(contain("goodbye")); // crazy?
```
## Failure messages matter

Too much time gets wasted trying to decipher why a test failed. Let's provide really helpful messages so developers can see right away what's wrong, without having to jump between the code, stacktrace, console, and back. This level of clarity may mean sacrificing abstraction or purity of implementation, since fewer messages can be reused and repurposed.