# Gröbner bases from scratch

Pure-Python implementation of Buchberger's algorithm and reduced Gröbner bases, written for my
Mathematics final-year project (TFG) at Universidad Rey Juan Carlos. No computer-algebra library is
used: monomials, polynomials, term orders and multivariate division are implemented by hand.

## What it does

- `monomial.py`: monomials with exact rational coefficients and term orders.
- `polynomial.py`: polynomial arithmetic, leading terms, univariate and multivariate division,
  Buchberger's algorithm and reduction to the reduced Gröbner basis.
- `main.py`: two applications that turn combinatorial problems into polynomial systems.

## Applications

**Graph 3-colouring.** Each vertex gets a variable constrained by `x(x-1)(x-2) = 0` (three
colours), and each edge adds a polynomial that vanishes only when its endpoints have different
colours. The graph is 3-colourable exactly when the reduced Gröbner basis is not `{1}`.

**Timetabling.** The same encoding with four time slots (`x(x-1)(x-2)(x-3) = 0`) and 44 variables,
one per class session: sessions that share a teacher or a group cannot be scheduled in the same slot.

## Run

```bash
python main.py
```

The timetabling example is large (44 variables), so expect it to take a while: it prints each
Buchberger iteration.

## License

MIT
