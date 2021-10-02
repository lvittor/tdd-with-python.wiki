# Test Driven Development (TDD) fundamentals

> *"**In TDD, the tests are written from the perspective of a class's public interface**. They focus on the class's behavior, not its implementation. Programmers write each test before the corresponding production code. This focuses their attention on <ins>creating interfaces that are easy to use rather than easy to implement</ins>, which improves the design of the interface."*
> — <cite>[The Art of Agile Development by James Shore and Shane Warden](https://www.jamesshore.com/v2/books/aoad1/test_driven_development)</cite>

## Four steps of TDD

In simple termns, in **TDD** you write your unit test first, watch it fail, and then implement code changes until the test passes.

![tdd](images/tdd.png)

### Step 1: Feature request

This is the hardest part of the **TDD** cycle because the concept of tests driving your code seems backwards.

Imagine what behavior you want your code to have, then think of a small increment. Next, think of a test that will fail unless that behavior is present.

### Step 2: Write a test

Now write the test. Write only enough code for the current increment of behavior. If it takes more, just try for a smaller increment next time.

### Step 3: Write code

The saying is, *"Don't write any production code unless you have a failing test."*

So, write just enough production code to get the test to pass. Don't worry about writing clean code, just do what you need to do to make the test pass.

### Step 4: Refactor

For each problem you see, refactor the code to fix it. Work in a series of very small refactorings and run the tests after each one.

### Step 5: Iterate

Each time you finish the **TDD** cycle, you add a tiny bit of well-tested, clean code.

The key to success with **TDD** is small increments.

## References

- [The Art of Agile Development: Test-Driven Development](https://www.jamesshore.com/v2/books/aoad1/test_driven_development)
- [Test Driven Development](https://www.martinfowler.com/bliki/TestDrivenDevelopment.html)

<div align="center">
<a href="https://github.com/lvittor/tdd-with-python/wiki/anatomy-of-a-test">
Back: Anatomy of a test
</a> |
<a href="https://github.com/lvittor/tdd-with-python/wiki/a-brief-introduction-of-the-case-study">
Next: A brief introduction of the case study
</a>
<br>
<a href="https://github.com/BraveJero">@BraveJero</a>
<a href="https://github.com/festevezz">@festevezz</a>
<a href="https://github.com/lvittor">@lvittor</a>
<a href="https://github.com/mbartellini">@mbartellini</a>
<a href="https://github.com/Ezequiel-Rodriguez ">@Ezequiel-Rodriguez</a>
<a href="https://github.com/juani-garcia ">@juani-garcia</a>
</div>
