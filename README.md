# Cookie Jar

CS50P OOP project: a Jar class with capacity, deposit, and withdraw, with unit tests.

Written for Harvard's CS50 Programming with Python (CS50P) object-oriented programming problem set. The `Jar` class models a cookie jar with a maximum `capacity` (12 by default) and a current `size`. Cookies can be added with `deposit(n)` and removed with `withdraw(n)`; both raise `ValueError` for negative amounts, deposits that exceed the jar's capacity, or withdrawals of more cookies than the jar holds. Printing a jar shows one 🍪 emoji per cookie in it.

## Usage

```python
from jar import Jar

jar = Jar()          # capacity 12
jar.deposit(3)
print(jar)           # 🍪🍪🍪
jar.withdraw(1)
print(jar.size)      # 2
```

## Tests

```bash
pytest test_jar.py
```

The unit tests cover initialization (including negative capacity), the string representation, and deposit/withdraw behavior and error cases.
