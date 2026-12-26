# Precise checks and shared set-up

**Covers:** pytest.approx, caplog, autouse, tmp_path_factory, pathlib.Path

## Small problems you will meet early {#overview}
You write a test for a price or an average, and it fails although the answer looks right. Or the thing you want to check is a message your program logged, not a value it returned. Or many tests need the same folder, and building it again for each one is wasteful. pytest has a small tool for each of these, and you will use them often.

## pytest.approx {#approx}
Computers store decimal numbers in binary, so `0.1 + 0.2` gives `0.30000000000000004`. A plain `==` then says the two are different. Wrap the expected value in `pytest.approx` and the comparison allows a tiny error: `assert 0.1 + 0.2 == pytest.approx(0.3)`. When you know how close is close enough, say so with `abs=` for a fixed distance or `rel=` for a share of the value. It also works on lists and dictionaries of numbers.

## caplog {#caplog}
Programs often report trouble through the `logging` module. Ask for the `caplog` fixture, run the code, and then look at `caplog.text` for the formatted output or `caplog.records` for each entry with its level and message. If you need messages below the warning level, call `caplog.set_level("INFO")` first.

## autouse {#autouse}
Normally a test gets a fixture only when it names it. Add `autouse=True` to the decorator, and every test that can see the fixture runs it without asking. It suits set-up that must never be forgotten, such as clearing a shared cache. Use it sparingly, because a reader of the test cannot see that it ran.

## tmp_path_factory {#tmp-path-factory}
`tmp_path` belongs to one test. A fixture with a wider scope cannot ask for it, and pytest reports a scope mismatch if it tries. Ask for `tmp_path_factory` instead and call `tmp_path_factory.mktemp("data")`. You get a new numbered folder that can live as long as the fixture does.

## pathlib.Path {#pathlib-path}
Both folder tools give you a `pathlib.Path`, the standard object for file locations. Join names with `/`, as in `folder / "report.txt"`, then use `write_text`, `read_text` or `exists` on the result.

## A worked example {#example}
Here is the rounding problem and the path object in plain Python:

```python
from pathlib import Path

total = 0.1 + 0.2
print(total)
print(total == 0.3)
print(abs(total - 0.3) < 1e-9)
print((Path("data") / "report.txt").name)
# 0.30000000000000004
# False
# True
# report.txt
```

The third line is roughly what an approximate comparison does for you. Now see the fixtures together:

```text
import logging
import pytest

@pytest.fixture(scope="session")
def data_dir(tmp_path_factory):
    return tmp_path_factory.mktemp("data")

def test_total():
    assert 0.1 + 0.2 == pytest.approx(0.3)

def test_warning(caplog):
    logging.warning("disk almost full")
    assert "disk" in caplog.text

def test_save(data_dir):
    path = data_dir / "out.txt"
    path.write_text("done")
    assert path.read_text() == "done"
```

Let's read it.

1. `data_dir` is built once for the run, and it asks for the factory, not for `tmp_path`.
2. `test_total` passes even though the sum is not exactly 0.3.
3. `test_warning` reads what the code logged, so nothing needs to be printed.

## A common mistake {#mistake}
A common slip is to use a very wide tolerance to make a failing test pass. Choose the tolerance from what the program promises, such as half a cent for money shown to two places. Another slip is to check a logged warning with a tool meant for Python warnings. A log message and a warning are different things.

## Key points {#key-points}
- Compare floats with `pytest.approx`, and set a tolerance that means something.
- `caplog` lets you assert on log messages.
- `autouse=True` runs a fixture for every test that can see it.
- Wider scopes use `tmp_path_factory`, and both give you a `pathlib.Path`.
