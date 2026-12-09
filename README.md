# C++ Inheritance — Whole and Decimal Numbers

An academic exercise using a base `Number` class and derived whole-number and decimal-number classes to demonstrate inheritance and multiplication.

## Run locally

With a C++17 compiler, from the repository root:

```sh
g++ -std=c++17 -include cmath gtinheritance2.cpp -o numbers
./numbers
```

The original source omits the `<cmath>` include for `pow`; the command above supplies it without changing the original exercise. Decimal values are entered as raw integers and decimal-place counts.
