# Python CLI tooling

## Fix buffered output

Generally output from unix CLI tooling is expected to be streamed to io dynamically, but by default Python will buffer print() statements. Some ways to solve this are:
* add `-u` option to the python command `python -u script.py`
* add `flush=True` to print calls `print("Some Output", flush=True)
* set PYTHONUNBUFFERED=1
* create a new print_unbuffered function from the `import functools` package  `print_unbuffered = functools.partial(print, flush=True)`
