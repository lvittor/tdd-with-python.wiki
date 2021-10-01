# Anatomy of a test

In the simplest terms, a test is meant to look at the result of a particular behavior, and make sure that result aligns with what you would expect.

## The four steps of a test (AAAC)

You can think of a test as being broken down into four steps:

    ┌───────┐   ┌─────┐   ┌──────┐   ┌───────┐
    │Arrange├──►│ Act ├──►│Assert├──►│Cleanup│
    └───────┘   └─────┘   └──────┘   └───────┘

1. **Arrange**: is where the testing conditions are set.

2. **Act**: is the state-changing action that kicks off the behavior we want to test.

3. **Assert**: is where the resulting output is contrasted with the expected one.

4. **Cleanup**: is where the test picks up after itself, so that further tests aren't affected by it.

## Tests must be deterministic

Non-deterministic tests have two problems, firstly they are useless, secondly they are useless.

Jokes aside, a good test code must always yield the same result from the same code.

## Writing clean test code

As with writing code in general, coming up with good and clean test code takes great care. Here are some of the best recommendations you can follow to write better test code:

- Test code is as important as production code.

- Test one condition per test. This helps you to keep your tests short and easy to debug.
- The four steps of a test (AAAC) are good mnemonics to keep your tests well-structured.
- Readability matters.  Try to find a balance between <a href="https://stackoverflow.com/questions/6453235/what-does-damp-not-dry-mean-when-talking-about-unit-tests">DRY and DAMP </a>code.

## References

- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

<div align="center">
<a href="Home.md">
Back: Home
</a> |
<a href="TDD.md">
Next: Test-driven development fundamentals
</a>
<br>
<a href="https://github.com/BraveJero">@BraveJero</a>
<a href="https://github.com/festevezz">@festevezz</a>
<a href="https://github.com/lvittor">@lvittor</a>
<a href="https://github.com/mbartellini">@mbartellini</a>
<a href="https://github.com/Ezequiel-Rodriguez ">@Ezequiel-Rodriguez</a>
<a href="https://github.com/juani-garcia ">@juani-garcia</a>
</div>
