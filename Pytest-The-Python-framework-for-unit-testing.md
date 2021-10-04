# Pytest: The Python framework for unit testing

[Pytest](https://docs.pytest.org/en/6.2.x/contents.html) is a framework that makes building simple and scalable tests easy. Tests are expressive and readable—no boilerplate code required. 

## Getting started with pytest

Most functional tests follow the four steps (AAAC) mentioned. Testing frameworks typically hook into your test’s assertions so that they can provide information when an assertion fails. However, even a small set of tests requires a fair amount of boilerplate code (unittest, for example). 

We'll be using the same files stated in [A brief introduction of the case study](https://github.com/lvittor/tdd-with-python/wiki/a-brief-introduction-of-the-case-study). Let's begin with the necessary tests that Point needs to implement.

### Command line interface

For a list of all the command-line options:


## TDD using pytest

Just like with unittest, we should follow all steps mentioned in [Test Driven Development (TDD) fundamentals](https://github.com/lvittor/tdd-with-python/wiki/Test-Driven-Development-(TDD)-fundamentals), but in order not to repeat the already explained method, we'll jump right into the end result.

```python
# test_point.py

import pytest

from src.Point import Point

@pytest.fixture
def setup(request):
    point = Point(3.0, 4.0)
    yield point

def test_get_x(setup):
    assert setup.get_x() == 3.0

def test_get_y(setup):
    assert setup.get_y() == 4.0
```

```python
# Point.py

class Point:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

    def get_x(self) -> float:
        return self.x
    
    def get_y(self) -> float:
        return self.y
```

We can test these using the pytest command:

```bash
$ poetry run pytest tests/test_point.py 
================================================================================= test session starts ==================================================================================
platform linux -- Python 3.9.7, pytest-5.4.3, py-1.10.0, pluggy-0.13.1
rootdir: 
collected 2 items                                                                                                                                                                      

tests/test_point.py ..                                                                                                                                                           [100%]

================================================================================== 2 passed in 0.02s ===================================================================================
```

With this example, we can further delve into some of the features pytest provides.

### Assertions
Firstly, we can observe the absence of different assert methods. Thanks to pytest’s detailed assertion introspection, only plain assert statements are needed, simplifying the workflow by allowing you to use Python's `assert` keyword directly. No imports or classes, you don’t need to learn or remember all the different self.assert* methods in unittest, either. If you can write an expression that you expect to evaluate to True, then pytest will test it for you.
What pytest provides is insight into the assert execution without the need to use different assert methods. If we were to change the previous example with the following code:

```python
# test_point.py

import pytest

from src.Point import Point

@pytest.fixture
def setup(request):
    point = Point(3.0, 4.0)
    yield point

def test_get_x(setup):
    assert setup.get_x() == 0.0

def test_get_y(setup):
    assert setup.get_y() == 4.0
```

The resulting output would be:

```bash
================================================================================= test session starts ==================================================================================
platform linux -- Python 3.8.10, pytest-5.4.3, py-1.10.0, pluggy-0.13.1
rootdir: /mnt/2E28C6BE28C68475/Users/Public/Documents/ITBA/5C/IngenieriaDeSoftwareI/TDD/tdd-with-python
collected 2 items                                                                                                                                                                      

tests/test_point.py F.                                                                                                                                                           [100%]

======================================================================================= FAILURES =======================================================================================
______________________________________________________________________________________ test_get_x ______________________________________________________________________________________

setup = <src.Point.Point object at 0x7f9c55d9ac40>

    def test_get_x(setup):
>       assert setup.get_x() == 0.0
E       assert 3.0 == 0.0
E        +  where 3.0 = <bound method Point.get_x of <src.Point.Point object at 0x7f9c55d9ac40>>()
E        +    where <bound method Point.get_x of <src.Point.Point object at 0x7f9c55d9ac40>> = <src.Point.Point object at 0x7f9c55d9ac40>.get_x

tests/test_point.py:13: AssertionError
=============================================================================== short test summary info ================================================================================
FAILED tests/test_point.py::test_get_x - assert 3.0 == 0.0
============================================================================= 1 failed, 1 passed in 0.06s ==============================================================================
```

Where we can easily read more information about what caused the assertion to fail.

### Pytest fixtures

As in unittest, we can setup up the arrange step with a set of fixtures. In the previous example, we saw a function preceeded by the `@pytest.fixture` decorator. With this, we can then use the function (setup in our case) as an argument of a test function. By default, setup is instanced once for every test function, to ensure clean starting conditions.

Let's see what else this feature has to offer:

```python
import pytest

from src.Point import Point

points = [
    {"x": 3.0, "y": 4.0},
    {"x": 1.0, "y": 2.0},
]

@pytest.fixture(scope="module", params=points)
def setup(request):
    point = Point(request.param["x"], request.param["y"])
    yield point
    # tearDown the point

@pytest.fixture(scope="module")
def set_origin(request):
    return Point(0, 0)

def test_get_x(setup):
    assert setup.get_x() in [3.0, 1.0]

def test_get_y(setup):
    assert setup.get_y() in [4.0, 2.0]

def test_distanceTo(setup, set_origin):
    assert pytest.approx(setup.distanceTo(set_origin), 1.0) in [5, 2.23]

def test_equals(setup, set_origin):
    assert set_origin != setup
    assert setup in [Point(_["x"], _["y"]) for _ in points]

def test_str():
    pass

def test_is():
    pass
```

The arguments passed to the first fixture, configure its scope and parameters received. In some tests, we can encounter significant time delays by repeatedly instancing the same object (for example, if a connection to a server is needed). This can be avoided if we alter the scope parameter. In the example, the same instance will be shared by all the test functions inside the module, resulting in a time improvement. However, we should be wary of the instance changing across tests. The available scopes are `function`, `class`, `module`, `package` and `session`.

We can also see that fixtures can request other fixtures and multiple at once.




HABLAR DE FIXTURE. REMARCAR LA DIFERENCIA CON UNITTEST
