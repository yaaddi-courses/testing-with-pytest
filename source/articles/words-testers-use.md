# Words for failures and messages

**Covers:** exception, exceptions, context manager, context-manager, regex

## Speaking the same language {#overview}
Documentation and error messages use a handful of words as if everyone knew them. If one of them is new to you, the whole sentence becomes hard to follow. Here are the ones about failures and how to check them, each with the place where you will meet it while testing. Once you know them, a failure report reads like plain English, and the tools that check failures make much more sense.

## exception {#exception}
When Python cannot carry on, it raises an exception, an object that describes what went wrong. Each kind has a name, such as `ValueError` or `TypeError`. If nothing handles it, the program stops and prints the chain of calls that led there. In a test, an unexpected one means failure.


## exceptions {#exceptions}
In the plural, you usually meet them as a family. Python arranges the kinds in a tree, where a broad kind includes the narrower ones below it. Catching `Exception` therefore catches nearly everything, which is convenient and risky. In a test, name the narrowest kind you expect, so that an unrelated mistake is not mistaken for success. You can list two kinds in a tuple when either one is acceptable.

## context manager {#context-manager}
A context manager is the object you place after the word `with`. It does something when the block begins and something when it ends, even if the block fails. Opening a file this way closes it for you. In tests, the same shape lets you say that a certain block must raise or warn.


## context-manager {#context-manager-hyphen}
With a hyphen, "context-manager" is the same idea, written that way when it describes another word, as in "context-manager syntax". You can write your own with `contextlib.contextmanager`: the code before `yield` runs on entry, and the code after it runs on exit. That shape may remind you of a fixture that uses `yield`.

## regex {#regex}
A regex, short for regular expression, is a pattern for searching text. The pattern `age` is found inside "bad age value", and `\d+` finds one or more digits. Some characters have special meanings, so brackets or dots in a message need care. `re.escape` adds the backslashes for you.


## A worked example {#example}
This short program raises a failure, catches it and searches its message:

```python
import re

try:
    int("abc")
except ValueError as error:
    print(type(error).__name__)
    print(bool(re.search("invalid", str(error))))
# ValueError
# True
```

Let's follow it.

1. `int("abc")` cannot make a number, so Python raises.
2. The `except` line catches that one kind and names the object `error`.
3. The pattern `invalid` is found somewhere inside the message, so the search succeeds.

## A common mistake {#mistake}
A common slip is to forget that a pattern is not plain text. A message such as "price (USD)" contains brackets, which a regex reads as a group, so the search fails although the text looks identical. Escape such messages before you search for them. Another slip is to wrap many lines in one block, so you cannot tell which of them failed.

## Key points {#key-points}
- An exception describes a failure, and its kinds form a tree.
- A context manager wraps a block with work before and after.
- A regex is a search pattern, so escape special characters.
