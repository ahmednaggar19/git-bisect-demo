# Calculator Demo - Git Bisect Tutorial

A simple calculator project to demonstrate `git bisect`.

## Features

- Addition
- Subtraction
- Multiplication
- Division
- Power
- Modulo

## Running Tests

```bash
python test_calculator.py
```

## Git Bisect Demo

This repository contains a bug introduced in one of the commits. Use `git bisect` to find it:

```bash
git bisect start
git bisect bad                    # Current commit is bad
git bisect good <early-commit>    # An early commit that works
git bisect run python test_calculator.py
```
