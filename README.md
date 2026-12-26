# uritemplate-blood: a port of the Python library uritemplate in Blood

uritemplate-blood is an independent port of part of the Python library [uritemplate](https://github.com/python-hyper/uritemplate) 4.2.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: URI templates of RFC 6570, filled with values. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`expand`, `partial`, `variables` and `URITemplate`, with all operators, prefixes, defaults and lists of pairs

**Limits:** Values must be plain Python types: text, numbers below 2^60, booleans, None, lists, tuples and dictionaries with text as keys. Lists inside lists, bytes and lone surrogates are not covered. `variables` returns a list instead of an ordered set, and there are no `URIVariable` objects.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/uritemplate-blood.git
cd uritemplate-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("uritemplate")
```

## Tests

3 tests in Blood, and 3261 cases with the same result as the original. The port refused 7 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Fill 4 templates of a web API | 0.175 | 0.0207 | 8.4 times faster |
| Fill one parsed template 100 times | 2.16 | 0.471 | 4.6 times faster |
| Names of the variables in 4 templates | 0.049 | 0.0112 | 4.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can uritemplate-blood replace the Python library uritemplate?

Only for the part it covers: `expand`, `partial`, `variables` and `URITemplate`, with all operators, prefixes, defaults and lists of pairs. Values must be plain Python types: text, numbers below 2^60, booleans, None, lists, tuples and dictionaries with text as keys. Lists inside lists, bytes and lone surrogates are not covered. `variables` returns a list instead of an ordered set, and there are no `URIVariable` objects. For input it does not cover it stops with an error. You build it yourself, and importing uritemplate still loads the original.

### Is uritemplate-blood faster than uritemplate?

In the main task (Fill 4 templates of a web API) this project measured 0.175 ms for the original and 0.0207 ms for the Blood version, which is 8.4 times faster. No measured task was slower.

### Does uritemplate-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause or Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
