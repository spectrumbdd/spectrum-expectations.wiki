Here are a collection of thoughts and ideas about the design of this library. Why would we consider building it?

## `expect()` as main entry point for familiarity across other spec-style runners

- It's how RSpec, Jasmine, Chai, Jest, et. al. express their assertions, so it fits in nicely with Spectrum. Switchers and polyglots will have little mental overhead getting up to speed.
- `assertThat` and `assertWhatever*` are already way overloaded in the Java world. Wait, which one did I import?
- Using a different entry point allows us to define different semantics if we like. For example, maybe the default is to run all assertions in a test rather than stopping on the first failure. A different keyword makes that less unexpected.

## Dead-simple extensibility

Writing a custom matcher or assertion is too difficult in Hamcrest ([example tutorial](https://www.planetgeek.ch/2012/03/07/create-your-own-matcher/)) and AssertJ ([official docs](http://joel-costigliola.github.io/assertj/assertj-core-custom-assertions.html)). Both require lots of boilerplate code and familiarity with a tricky API. On teams, I've seen most developers who try to write a custom matcher give up and end up instead with lots of smaller, less-clear assertions or a use a mega helper method instead. Occasionally, there's a hero dev willing to plow through the API and make some nice assertions/matchers that the rest of the team loves, but they treat it like it was black magic.

It would be wonderful if writing a custom assertion was so easy people do it all the time.

## Failure messages matter

Too much time gets wasted trying to decipher why a test failed. Let's provide really helpful messages so developers can see right away what's wrong, without having to jump between the code, stacktrace, console, and back. This level of clarity may mean sacrificing abstraction or purity of implementation, since fewer messages can be reused and repurposed. IMHO, the error messages from JUnit, Hamcrest, and even AssertJ leave something to be desired.