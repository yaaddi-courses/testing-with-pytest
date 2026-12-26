# Faster feedback and newer test features

**Covers:** --lf, -s, subtests, pytest-asyncio, flaky

## The loop you repeat all day {#overview}
You change the code, run the tests, read a failure and change the code again. Anything that shortens this loop pays for itself quickly. This article shows how to repeat only what failed, how to see your own printed lines, and two features you will meet in newer projects.

## --lf {#lf}
`--lf` is short for last failed. pytest remembers the outcome of the previous run in its cache, and with this flag it runs only the tests that failed. Its cousin `--ff`, failed first, runs those first and then everything else. When you want one particular test, name it with two colons: `pytest test_cart.py::test_total`.

## -s {#s}
pytest captures what tests print and shows it only for failures. `-s` turns capturing off, so lines appear as they happen. It helps while you explore, but leave it out of your normal runs, because the output becomes noisy.

## subtests {#subtests}
Sometimes you only learn the cases while the test is running, for example the files found in a folder. Parametrizing cannot help, because it needs the list before the run starts. The `subtests` fixture, built in since pytest 9.0, lets you open a block with `with subtests.test(name=value):` for each case. A failing block is reported, and the loop carries on.

## pytest-asyncio {#pytest-asyncio}
A test written as `async def` returns a coroutine, and something has to run it. pytest alone does not, and it marks such a test as failed. Install `pytest-asyncio` or `anyio`. With pytest-asyncio, add `@pytest.mark.asyncio` above the test, or set the mode to `auto` in your settings.

## flaky {#flaky}
A flaky test passes and fails without any change to the code. Common causes are shared data, dependence on the order of tests, real time and real networks. Running it again hides the cause. Find what differs between a passing run and a failing one, and remove that difference.

## A worked example {#example}
This small program shows why collecting every failure matters:

```python
cases = {"a.csv": 3, "b.csv": 0, "c.csv": 5, "d.csv": 0}
empty = [name for name, rows in cases.items() if rows == 0]
print(empty)
# ['b.csv', 'd.csv']
```

A plain `assert` inside a loop would stop at `b.csv`, and you would learn about `d.csv` only on the next run. With subtests you see both at once:

```text
def test_reports_have_rows(subtests):
    for name, rows in load_reports():
        with subtests.test(name=name):
            assert rows > 0
```

An asynchronous test looks like this:

```text
import pytest

@pytest.mark.asyncio
async def test_fetch():
    assert await fetch_count() == 3
```

A working day might then go like this.

1. Run `pytest` and see two failures among 300 tests.
2. Fix the first one and run `pytest --lf`, which runs only those two.
3. Add a `print` where you are unsure, and run `pytest --lf -s` to read it.
4. When both pass, run the whole suite once more.

The arithmetic is easy to check. If the full suite takes 90 seconds and the two tests take 1 second, ten rounds cost 10 seconds instead of 900.

## A common mistake {#mistake}
A common slip is to trust `--lf` alone and forget the final full run, so a change that broke something else goes unnoticed. Another slip is to write an `async def` test with no plugin and wonder why it fails.

## Key points {#key-points}
- `--lf` reruns the last failures, `--ff` runs them first, and `file::name` picks one test.
- `-s` shows printed lines while tests run.
- Subtests report every failing case found at run time.
- Coroutine tests need a plugin.
- Treat a flaky test as a bug with a cause.
