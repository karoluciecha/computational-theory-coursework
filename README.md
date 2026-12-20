# Computational Theory Coursework - Atlantic Technological University

This repository contains my solutions to the Computational Theory problems for my 4th-year module during the Winter 2026 / 2027 semester.

The main submission file is [`problems.ipynb`](problems.ipynb), which develops a complete SHA-256 implementation in Python using NumPy.

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- NumPy

The packages listed in [`requirements.txt`](requirements.txt) provide the required environment.

## Setup

Clone the repository and move into its directory:
```bash
git clone https://github.com/karoluciecha/computational-theory-coursework.git
cd computational-theory-coursework
```

Create and activate a virtual environment:
```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:
```bash
.venv\Scripts\activate
```

Install the dependencies:
```bash
python -m pip install -r requirements.txt
```

Verify the installation:
```bash
python -m pip list
which python
```

## Running the Notebook

Start Jupyter Notebook:
```bash
jupyter notebook problems.ipynb
```

Run the notebook from top to bottom.

The notebook should be run with a restarted kernel to ensure that all cells execute sequentially and reproducibly.

## Repository Structure
```text
.
├── .gitignore
├── AGENTS.md
├── problems.ipynb
├── README.md
└── requirements.txt
```

## References

The implementation is based on the following sources:

### Standard

1. NIST, [FIPS PUB 180-4: Secure Hash Standard (SHS)](https://doi.org/10.6028/NIST.FIPS.180-4), August 2015. The specification of SHA-256: words, padding, constants and the compression function.

### Test values

2. NIST, [SHA-256 example](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf). Worked examples for the one-block message `"abc"` and a two-block message, listing the padded blocks, the working variables after every round, and the hash values.

### NumPy

3. NumPy, [Data types](https://numpy.org/doc/stable/user/basics.types.html). Fixed-size integer types such as `uint32`, and how overflow behaves.
4. NumPy, [Data type objects (`dtype`)](https://numpy.org/doc/stable/reference/arrays.dtypes.html). Includes the byte-order codes such as `">u4"`.
5. NumPy, [`numpy.array`](https://numpy.org/doc/stable/reference/generated/numpy.array.html). Creates arrays from lists.
6. NumPy, [`numpy.add`](https://numpy.org/doc/stable/reference/generated/numpy.add.html). Addition with a chosen result type.
7. NumPy, [`numpy.frombuffer`](https://numpy.org/doc/stable/reference/generated/numpy.frombuffer.html). Turns `bytes` into an array.
8. NumPy, [`numpy.reshape`](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html). Cuts a list of words into rows of blocks.
9. NumPy, [`ndarray.tobytes`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.tobytes.html). Turns an array of words back into bytes.
10. NumPy, [`numpy.invert`](https://numpy.org/doc/stable/reference/generated/numpy.invert.html). Bitwise NOT (`~`), which flips exactly 32 bits of a `uint32`.
11. NumPy, [`numpy.right_shift`](https://numpy.org/doc/stable/reference/generated/numpy.right_shift.html) and [`numpy.left_shift`](https://numpy.org/doc/stable/reference/generated/numpy.left_shift.html). The `>>` and `<<` shifts used to build the 32-bit rotation `ROTR`, and the shift $\mathrm{SHR}$ in the lowercase sigma functions.

### Python and text encoding

12. Python Software Foundation, [`bytes` objects](https://docs.python.org/3/library/stdtypes.html#bytes-objects), [`str.encode`](https://docs.python.org/3/library/stdtypes.html#str.encode), [`int.from_bytes`](https://docs.python.org/3/library/stdtypes.html#int.from_bytes) and [`int.to_bytes`](https://docs.python.org/3/library/stdtypes.html#int.to_bytes). How text becomes bytes, and how integers and bytes convert in either direction.
13. Python Software Foundation, [Bitwise operations on integer types](https://docs.python.org/3/library/stdtypes.html#bitwise-operations-on-integer-types). The `&`, `|`, `^`, `~`, `>>` and `<<` operators used by `Ch`, `Maj` and `ROTR`.
14. Python Software Foundation, [Numeric types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex). The `%` (remainder) operator used to test whether a number divides another exactly.

### Prime numbers

15. OEIS Foundation, [A000040: The prime numbers](https://oeis.org/A000040). The reference list of primes used to check `primes(n)`, including that the 64th prime is 311.
16. Wikipedia, [Prime number](https://en.wikipedia.org/wiki/Prime_number) and [Trial division](https://en.wikipedia.org/wiki/Trial_division). The definition of a prime, and the method `primes(n)` uses to find them.
17. Wikipedia, [Nothing-up-my-sleeve number](https://en.wikipedia.org/wiki/Nothing-up-my-sleeve_number). Why SHA-2 builds its constants from prime numbers.

### Round constants and precision

18. NumPy, [`numpy.cbrt`](https://numpy.org/doc/stable/reference/generated/numpy.cbrt.html), [`numpy.floor`](https://numpy.org/doc/stable/reference/generated/numpy.floor.html) and [`ndarray.astype`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.astype.html). Cube roots, fractional parts and the conversion to `uint32` used to generate the round constants.
19. Python Software Foundation, [Floating-point arithmetic: issues and limitations](https://docs.python.org/3/tutorial/floatingpoint.html). Why decimal numbers are stored as close approximations.
20. Wikipedia, [Double-precision floating-point format](https://en.wikipedia.org/wiki/Double-precision_floating-point_format). The 53 bits of precision in a `float64`.

### Block parsing

21. Python Software Foundation, [Generators](https://docs.python.org/3/tutorial/classes.html#generators). Functions that use `yield` to hand back results one at a time, as `block_parse(msg)` does with message blocks.

### Compression function

22. Python Software Foundation, [`zip`](https://docs.python.org/3/library/functions.html#zip). Pairs up two sequences item by item, as `add_to_hash(H, state)` does with the hash value and the working variables.

### Complete SHA-256

23. NumPy, [`numpy.sqrt`](https://numpy.org/doc/stable/reference/generated/numpy.sqrt.html). Square roots, used to rebuild the initial hash value $H^{(0)}$ from the first 8 primes.
24. Python Software Foundation, [`enumerate`](https://docs.python.org/3/library/functions.html#enumerate) and [`set`](https://docs.python.org/3/library/stdtypes.html#set). Counting the blocks as `sha256` processes them, and checking that different messages give different hashes.

### Verification

25. Python Software Foundation, [`hashlib`](https://docs.python.org/3/library/hashlib.html). Python's own SHA-256, used to check `sha256(msg)` on every test message.
26. Python Software Foundation, [`time.perf_counter`](https://docs.python.org/3/library/time.html#time.perf_counter). Measures how long the tests take.

## Progress Tracking

GitHub Issues are used to track the progress of Problems 1 - 6. Each issue records the relevant work, tests, explanations, and completion status for that problem.