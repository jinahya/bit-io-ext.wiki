<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [`PrimitiveType`](#primitivetype)
    - [`NumericType`](#numerictype)
        - [`IntegratlType`](#integratltype)
        - [`FloatingPointType`](#floatingpointtype)
    - [`boolean`](#boolean)
- [`ReferenceType`](#referencetype)
    - [`ClassOrInterfaceType`](#classorinterfacetype)

<!-- markdown-toc end -->

# `PrimitiveType`

## `NumericType`

### `IntegralType`

All integral types, except the `char` type, are processed differently depending on the `unsigned` flag.

type     | min `size` | max `size` (unsigned/signed) |notes
---------|------------|------------------------------|-----
`byte`   | `1`        | `7`/ [Byte.SIZE]             |
`short`  | `1`        | `15` / [Short.SIZE]          |
`int`    | `1`        | `31` / [Integer.SIZE]        |
`long`   | `1`        | `63` / [Long.SIZE]           |
`char`   | `1`        | [Character.SIZE]             |

When the `unsigned` flag is `true`, the bit sequence is the lower `size` bits of the value whose range
is `[0..+2ⁿ-1], n = size`.

When the `unsigned` flag is `false`, the bit sequence is the left most bit followed by the lower `size - 1` bits of the
value whose range is `[-2ⁿ..+2ⁿ-1], n = size - 1`.

written    | unsigned | size | bit sequence (read)     | notes
-----------|----------|------|-------------------------|-------
`10001110` | `true`   | `2`  | `______10` (`00000010`) |
`10001110` | `true`   | `3`  | `_____110` (`00000110`) |
`10001110` | `true`   | `7`  | `_0001110` (`00001110`) |
`10001110` | `flase`  | `4`  | `1____110` (`11111110`) |
`10001110` | `flase`  | `6`  | `1__01110` (`11101110`) |
`10001110` | `flase`  | `7`  | `1_001110` (`11001110`) |
`10001110` | `flase`  | `8`  | `10001110` (`10001100`) |

The bit sequence for the `char` type is same as that of other integral types as if the `unsigned` is `true`.

### `FloatingPointType`

For floating-point types, namely the `float` type and the `double` type, the *exponent* part and *significand* part are
processed separately.

From a integral representation of each type, the bit sequence is as follows,

* The left most `1`-bit.
* The lower `E`-bit(s) of the *exponent* part.
* The left most `S`-bit(s) of the *significand* part.

The minimum/maximum number of bits for each part are specified in the following table.

type | min `E` | max `E` | min `S` | max `S` |notes
---------|-----|---------|---------|---------|-----
`float`  | `1` | `8`     | `1`     | `23`    |
`double` | `1` | `11`    | `1`     | `52`    |

### Predefined schemes

As set of predefined schemes are defined, especially for efficiency.

#### Zero values.

The `1`-bit sequence for signaling positive or negative *zero* values. See [FloatWriter.CompressedZero]
and [FloatReader.CompressedZero].

written | bit sequence (read)                             | notes
--------|-------------------------------------------------|-------
`0...`  | `0` (`0b0__00000000__0000000000000000_0000000`) |
`1...`  | `1` (`0b1__00000000__0000000000000000_0000000`) |

#### Infinities

The `1`-bit sequence for signaling positive *Infinity* or negative *Infinity*. See [FloatWriter.CompressedInfinity]
and [FloatReader.CompressedInfinity].

written | bit sequence (read)                             | notes
--------|-------------------------------------------------|-------
`0...`  | `0` (`0b0__11111111__0000000000000000_0000000`) |
`1...`  | `1` (`0b1__11111111__0000000000000000_0000000`) |

#### Subnormal values

The `S` bit(s) plus `1` (sign) bit sequence for subnormal values. The `LmSboS`(`left-most-S-bit-of-significand`) bits
should be evaluated as a non-zero value. See [FloatWriter.CompressedSubnormal] and [FloatReader.CompressedSubnormal].

written                  | bit sequence (read)                      | notes
-------------------------|------------------------------------------|-------
`0b0_..._<significand>`  | `0<LmSboS>` (`0b0__00000000__<LmSboS>`)  |
`0b1_..._<significand>`  | `1<LmSboS>` (`0b1__00000000__<LmSboS>)`  |

#### NaNs

The `S` bit(s) plus `1` (sign) bit sequence for subnormal values. The `LmSboS`(`left-most-S-bits-of-significand`) bits
should be evaluated as a non-zero value. See [FloatWriter.CompressedNaN] and [FloatReader.CompressedNaN].

written                  | `significandSize` | bit sequence (read)                     | notes
-------------------------|-------------------|-----------------------------------------|-------
`0b0_..._<significand>`  | `S`               | `0<LmSboS>` (`0b0__11111111__<LmSboS>`) |
`0b1_..._<significand>`  | `S`               | `1<LmSboS>` (`0b1__11111111__<LmSboS>)` |
`Float.NaN`              | `1`               | `01` (`0b0__11111111__1000...`)         |
`Double.NaN`             | `1`               | `01` (`0b0__11111111_111__1000...`)     |

## `boolean`

Only `1` bit is used for `boolean` values, `0b0` for `false` values and `0b1` for `true` values.

type      | size | notes
----------|------|------------------------------------
`boolean` | `1`  | `0b0` for `false`, `0b1` for `true`

# `ReferenceType`

## `ClassOrInterfaceType`

You can use `BitReader<T>` and/or `BitWriter<T>` for reading/writing reference types.

## `ArrayType`


[Byte.SIZE]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Byte.html#SIZE

[Short.SIZE]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Short.html#SIZE

[Integer.SIZE]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Integer.html#SIZE

[Long.SIZE]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Long.html#SIZE

[Character.SIZE]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#SIZE


[FloatWriter.CompressedZero]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatWriter.CompressedZero.html

[FloatReader.CompressedZero]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatReader.CompressedZero.html

[FloatWriter.CompressedInfinity]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatWriter.CompressedInfinity.html

[FloatReader.CompressedInfinity]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatReader.CompressedInfinity.html

[FloatWriter.CompressedSubnormal]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatWriter.CompressedSubnormal.html

[FloatReader.CompressedSubnormal]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatReader.CompressedSubnormal.html

[FloatWriter.CompressedNaN]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatWriter.CompressedNaN.html

[FloatReader.CompressedNaN]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/FloatReader.CompressedNaN.html
