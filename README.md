# hirsel.ai/intx

Pure Hirsel arithmetic for unsigned 128- and 256-bit integers, signed
128-bit integers, and unsigned fixed point with 18 decimal places.
The package uses the toolchain standard library and requires no grants.

With the package bound to `ix`, this example divides an exact product and
rounds a fixed-point value to a whole number.

```hirsel
pub fn example() -> Result[(), ix.Error] {
    let n = ix.u128.MAX
    let q = ix.u128.mul_div(n, n, n, Floor)?
    assert(q == n)

    let x = ix.fixed.parse("2.5")?
    assert(ix.fixed.to_u64(x, HalfEven)? == 2)
    assert(ix.fixed.to_u64(x, HalfUp)? == 3)
    Ok(())
}
```

## Integers

| Module | Type | Range | High and low halves |
| --- | --- | --- | --- |
| `ix.u128` | `U128` | 0 through 2¹²⁸ − 1 | `u64`, `u64` |
| `ix.i128` | `I128` | −2¹²⁷ through 2¹²⁷ − 1 | `i64`, `u64` |
| `ix.u256` | `U256` | 0 through 2²⁵⁶ − 1 | `U128`, `U128` |

The records expose `hi` and `lo`. All three support equality, numeric
ordering and `order.compare`. Each module exports `ZERO`, `ONE` and `MAX`.
The signed module also exports `MIN`.

- `from_u64`, `from_i64`, `to_u64` and `to_i64` convert scalar values.
  Widening is infallible when the full source range fits. Every other
  conversion returns a `Result` with `Overflow` for out-of-range values.
- Use `u256.from_u128` and `u256.to_u128` between unsigned widths.
  The signed module provides `from_u128`, `from_u256`, `to_u128` and
  `to_u256`. Negative values cannot convert to unsigned values.
- `from_le_bytes`, `to_le_bytes`, `from_be_bytes` and `to_be_bytes` use
  `Inline[u8, 16]` or `Inline[u8, 32]`. Signed bytes use two's complement.
- `parse` accepts decimal digits. `parse_hex` accepts hexadecimal digits in
  either case without a prefix. Signed input allows a leading minus.
  Leading zeros are allowed. Whitespace, separators and plus signs are
  invalid. `to_decimal` and `to_hex` emit minimal digits with a minus for
  negatives. Hex output uses lowercase. Zero always prints as `0`.
- `bit_and`, `bit_or`, `bit_xor`, `bit_not`, `leading_zeros`,
  `trailing_zeros` and `bit_len` operate on the fixed-width bit pattern.
  Zero has length zero and both zero counts equal the width. Negative
  values have length 128. Use `is_zero` and, for signed values, `is_negative`.
- `shl` and `shr` take a `u32` bit count. Use multiples of 64 to shift
  whole words. Shifted-out bits are discarded. Signed right shifts extend
  the sign and all other shifts fill with zeros. Counts at least the width
  yield the fill pattern, including −1 for a negative signed right shift.

## Arithmetic and rounding

For `add`, `sub` and `mul`, choose `checked_` to return a typed error,
`wrapping_` to reduce modulo 2 raised to the integer width, or
`saturating_` to clamp to the nearest endpoint. The signed module applies
the same rules to `neg` and `abs`. At `MIN` these return `Error(Overflow)`,
`MIN` and `MAX` respectively. `unsigned_abs` returns the exact magnitude.

`div_rem(a, b)` returns the quotient and remainder together.
`checked_div` and `checked_rem` select one result. Division truncates
toward zero, so a nonzero remainder has the dividend's sign. All three
return `DivisionByZero` for zero divisors and `Overflow` for signed
`MIN / -1`, including the remainder operation.

`mul_div(a, b, d, mode)` divides the exact product by `d` and rounds once.
The product uses 256 bits for 128-bit operands and 512 bits for 256-bit
operands. Only the rounded result must fit the destination.

| `ix.Rounding` | Direction |
| --- | --- |
| `Floor` | Toward negative infinity |
| `Ceil` | Toward positive infinity |
| `HalfEven` | Nearest, with ties going to the even integer |
| `HalfUp` | Nearest, with ties going away from zero |

## Fixed point

`ix.fixed.FixedU128` represents `raw / SCALE`, where `SCALE` is 10¹⁸.
The range is 0 through 340282366920938463463.374607431768211455.
Use `from_raw` and `to_raw` for scaled `U128` values. `from_u64` and
`from_u128` take whole numbers. `to_u64` and `to_u128` take a rounding
mode and check the rounded whole number.

`parse` requires one or more decimal digits, optionally followed by a
point and 1–18 fractional digits. It never rounds. `to_decimal` omits
trailing fractional zeros and the point for whole numbers.

Addition and subtraction have checked and saturating forms. For
`mul(a, b, mode)`, `div(a, b, mode)` and `mul_div(a, b, d, mode)`, the raw
results before rounding are respectively `A * B / SCALE`, `A * SCALE / B`
and `A * B / D`, where capitals denote raw values. Each operation rounds
once to a multiple of 10⁻¹⁸ in the specified direction. Chaining `mul` and `div`
rounds twice and can produce a different result from `mul_div`.

The shared `ix.Error` variants are `Overflow` for values outside the
destination range, `DivisionByZero`, `Invalid` for malformed text and
`Precision` for more than 18 fractional digits.

## Run the laws

`tests/python_laws.hirsel` recomputes `tests/vectors.hirsel`, whose expected values come
from CPython's `int`: carries, borrows, products and quotients at every limb edge, all
four rounding modes, shifts up to the largest `u32`, and text at and past the bounds.

```sh
hirsel fmt --check .
hirsel check . --frozen
hirsel test . --all --frozen -j 2 --test-timeout 300
```
