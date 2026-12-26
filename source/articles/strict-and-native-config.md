# A settings file of its own and strict checking

**Covers:** pytest.toml, strict mode

## Newer options for a familiar job {#overview}
Every project needs one agreed place for its test settings. Since pytest 9.0 you have two more choices to make: whether to give pytest a file of its own, and how strict it should be. Neither is hard, and both can save you from a confusing afternoon.

## pytest.toml {#pytest-toml}
`pytest.toml` is a file read by pytest and nothing else. It sits in the root of the project and holds one `[pytest]` table. The values are real TOML: lists are lists, and true is true. That is easier to read than long strings with spaces in them.

It also has the highest priority. If both `pytest.toml` and `pyproject.toml` exist, pytest uses only the first and ignores the pytest table in the second. It does not merge them. The header of a run tells you which file won, so read the `configfile:` line when a setting seems to have no effect.

## Strict mode {#strict-mode}
By default pytest forgives small mistakes. A misspelled marker only gives a warning, and an unknown setting is easy to overlook. Setting `strict = true` asks pytest to treat such things as errors. It switches on the checks for unknown settings, unregistered markers, expected failures that pass, and repeated case names in parametrized tests.

A later pytest release may add new checks to strict mode. That is useful if you want them, and surprising if you do not. Pin your pytest version, or turn on the single options you care about instead.

## Which file should you use? {#choice}
If the project already keeps everything in `pyproject.toml`, stay there. Use the `[tool.pytest]` table for TOML types, or keep `[tool.pytest.ini_options]` if older pytest versions must work. Choose `pytest.toml` when you want test settings apart from packaging. Whatever you choose, keep only one.

## A worked example {#example}
Here is a complete file:

```text
[pytest]
testpaths = ["tests"]
addopts = ["-v"]
strict = true
markers = ["slow: tests that take more than a second"]
```

Now suppose someone types `@pytest.mark.slwo` above a test.

| Setting | What happens |
|---|---|
| no strict setting | the test runs, and a warning names the unknown marker |
| `strict = true` | collection stops with an error that names `slwo` |

The first row is easy to miss among other output. The second cannot be missed.

You can picture the priority rule with a few lines of Python:

```python
order = ["pytest.toml", "pytest.ini", "pyproject.toml", "tox.ini", "setup.cfg"]
present = {"pyproject.toml", "pytest.toml"}
print(next(name for name in order if name in present))
# pytest.toml
```

The program picks the first name in the list that exists, which is how one file wins.

Let's walk through adding the file to an existing project.

1. Copy the settings from your old table into `pytest.toml`, under `[pytest]`.
2. Turn strings such as `"-v -ra"` into lists such as `["-v", "-ra"]`.
3. Delete the old table, so that nobody edits it by mistake.
4. Run the tests and check the `configfile:` line.

## A common mistake {#mistake}
A common slip is to add `pytest.toml`, even an empty one, to a project that keeps its settings elsewhere. The empty file wins, and every other setting silently disappears from the run. Another slip is to switch on strict mode just before a release, when a new error is least welcome.

## Key points {#key-points}
- `pytest.toml` is pytest's own file and takes priority over the others.
- Only one file is read, and settings are never merged.
- `strict = true` turns forgiving warnings into errors.
- Pin the pytest version if you rely on strict mode.
- Check the `configfile:` line when in doubt.
