# Plugins, environments and stand-ins

**Covers:** plugin, plugins, virtual environment, mock, mocks, mocking, MagicMock, call_count

## The pieces around your tests {#overview}
A test suite rarely stands alone. It runs inside an installation of Python, it uses add-ons, and it often replaces parts of your program with stand-ins. The words for these pieces come up in almost every project, so it pays to have a clear picture of each one before you meet it in an error message.

## plugin {#plugin}
A plugin is a separate package that adds features to pytest. You install it with pip, and pytest finds it by itself. It may bring a fixture, a command-line flag or both. You can see the loaded ones in the header of a run.


## plugins {#plugins}
Most projects use several at once. Each one is listed in your requirements file, so that a teammate and the build server install the same set. If a flag is reported as unrecognised, the plugin that provides it is probably missing from the environment you are running in.

## virtual environment {#virtual-environment}
A virtual environment is a private folder of installed packages for one project. Create it with `python -m venv .venv` and activate it before you install anything. Two projects can then need different versions without a quarrel.


## mock {#mock}
A mock is a stand-in object that accepts any call and records it. You give it the answer to return, and afterwards you ask how it was used. It replaces things that are slow, costly or hard to control.


## mocks {#mocks}
Several mocks often work together, one for each outside service. Give each a clear name, so that a failure message tells you which one was used wrongly.

## mocking {#mocking}
Mocking is the act of putting such a stand-in in place for a while. The important habit is to undo it afterwards, so that the next test sees the real thing. A fixture or a `with` block can do that for you.

## MagicMock {#magicmock}
`MagicMock` is the kind of mock that also supports Python's special behaviour, such as `len()`, indexing and use after `with`. It is what `mocker.patch` usually puts in place of the real thing.


## call_count {#call-count}
`call_count` is a number kept by every mock: how many times it was called. Read it when the number itself matters, for example to check that a failed request was tried three times.


## A worked example {#example}
This short program counts the calls made to a stand-in:

```python
from unittest import mock

send = mock.MagicMock(side_effect=[TimeoutError("slow"), "ok"])
for attempt in range(3):
    try:
        print(send("hello"))
        break
    except TimeoutError as error:
        print(error)
print(send.call_count)
# slow
# ok
# 2
```

Let's follow it.

1. The first call fails, as we prepared it to.
2. The second call answers "ok", and the loop ends.
3. The counter shows 2, so there was exactly one retry.

## A common mistake {#mistake}
A common slip is to install packages without activating the environment, and then to wonder why the tests cannot find them. Another is to believe a stand-in proves that the real service works. It proves only how your code behaved towards it.

## Key points {#key-points}
- A plugin adds features, and a virtual environment keeps them per project.
- A mock records calls, and `call_count` counts them.
- Mocking is temporary, so always put the real thing back.
