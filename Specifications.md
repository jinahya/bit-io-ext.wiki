<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Primitive types](#primitive-types)
    - [Numeric types](#numeric-types)
        - [Integral types](#integral-types)
        - [Floating-point types](#floating-point-types)
            - [Zero values.](#zero-values)
                - [Related classes](#related-classes)
            - [Infinities](#infinities)
                - [Related classes](#related-classes-1)
            - [Subnormal values](#subnormal-values)
                - [Related classes](#related-classes-2)
            - [NaNs](#nans)
                - [Related classes](#related-classes-3)
                - [Ignoring the sign bit](#ignoring-the-sign-bit)
    - [boolean](#boolean)
- [Reference types](#reference-types)
    - [Class or Interface types](#class-or-interface-types)
        - [Compressed ASCII (87%, approximately)](#compressed-ascii-87-approximately)
            - [Printable only (85%, approximately)](#printable-only-85-approximately)
        - [Compressed UTF-8 (72%, approximately)](#compressed-utf-8-72-approximately)
    - [Array types](#array-types)
        - [Primitive arrays](#primitive-arrays)
            - [ByteArray(Reader|Writer)](#bytearrayreaderwriter)
        - [`T[]`](#t)
        - [`List<T>`](#listt)

<!-- markdown-toc end -->

# Primitive types

## Numeric types

### Integral types

All integral types, except the `char` type, are processed differently depending on the `unsigned` flag.

type     | min `size` | max `size` (unsigned / signed) |notes
---------|------------|--------------------------------|-----
`byte`   | `1`        | `7`/ [Byte.SIZE]               |
`short`  | `1`        | `15` / [Short.SIZE]            |
`int`    | `1`        | `31` / [Integer.SIZE]          |
`long`   | `1`        | `63` / [Long.SIZE]             |
`char`   | `1`        | [Character.SIZE]               |

When the `unsigned` flag is `true`, the bit sequence is the lower `size` bits of the value whose range
is `[0..+2ⁿ-1], where n = size`.

When the `unsigned` flag is `false`, the bit sequence is the left most bit followed by the lower `size - 1` bits of the
value whose range is `[-2ⁿ..+2ⁿ-1], where n = size - 1`.

written    | unsigned | size | bit sequence | read       | notes
-----------|----------|------|--------------|------------|-------
`10001110` | `true`   | `2`  | `______10`   | `00000010` |
`10001110` | `true`   | `3`  | `_____110`   | `00000110` |
`10001110` | `true`   | `7`  | `_0001110`   | `00001110` |
`10001110` | `flase`  | `4`  | `1____110`   | `11111110` |
`10001110` | `flase`  | `6`  | `1__01110`   | `11101110` |
`10001110` | `flase`  | `7`  | `1_001110`   | `11001110` |
`10001110` | `flase`  | `8`  | `10001110`   | `10001100` |

The bit sequence for the `char` type is same as that of other integral types as if the `unsigned` is `true`.

### Floating-point types

For floating-point types, namely the `float` type and the `double` type, the *exponent* part and *significand* part are
processed separately.

From a integral representation of each type, the bit sequence is as follows,

* The left most `1`-bit.
* The lower `E`-bit(s) of the *exponent* part.
* The left most `S`-bit(s) of the *significand* part.

The minimum/maximum number of bits for each part are specified in the following table.

type     | min `E` | max `E` | min `S` | max `S` |notes
---------|---------|---------|---------|---------|-----
`float`  | `1`     | `8`     | `1`     | `23`    |
`double` | `1`     | `11`    | `1`     | `52`    |

As set of predefined schemes are defined, especially for efficiency.

#### Zero values.

The `1`-bit sequence for signaling positive *zero* or negative *zero*.

written | bit sequence | read                        | notes
--------|--------------|-----------------------------|--------
`0...`  | `0`          | `0b0__00000000__000...`     |
`1...`  | `1`          | `0b1__00000000_000__000...` | `double`                 

##### Related classes

* [FloatWriter.CompressedZero]
* [FloatReader.CompressedZero]
* [DoubleWriter.CompressedZero]
* [DoubleReader.CompressedZero]

#### Infinities

The `1`-bit sequence for signaling positive *Infinity* or negative *Infinity*.

written | bit sequence | (read)                      | notes
--------|--------------|-----------------------------|--------
`0...`  | `0`          | `0b0__11111111__000...`     |
`1...`  | `1`          | `0b1__11111111_111__000...` | `double`                 

##### Related classes

* [FloatWriter.CompressedInfinity]
* [FloatReader.CompressedInfinity]
* [DoubleWriter.CompressedInfinity]
* [DoubleReader.CompressedInfinity]

#### Subnormal values

The `S` bit(s) plus `1` (sign) bit sequence for subnormal values. The `LmSboS`(`left-most-S-bit-of-significand`) bits should be evaluated as a non-zero value.

written                  | bit sequence|  read                        | notes
-------------------------|-------------|------------------------------|--------
`0b0_..._<significand>`  | `0<LmSboS>` | `0b0__00000000__<LmSboS>`    |
`0b1_..._<significand>`  | `1<LmSboS>` | `0b1__00000000_000_<LmSboS>` | `double`                      

##### Related classes

* [FloatWriter.CompressedSubnormal]
* [FloatReader.CompressedSubnormal]
* [DoubleWriter.CompressedSubnormal]
* [DoubleReader.CompressedSubnormal]

#### NaNs

The `S` bit(s) plus `1` (sign) bit sequence for subnormal values. The `LmSboS`(`left-most-S-bits-of-significand`) bits should be evaluated as a non-zero value.

written                  | `S` | bit sequence (read)                     | notes
-------------------------|-----|-----------------------------------------|-------
`0b0_..._<significand>`  | `S` | `0<LmSboS>` (`0b0__11111111__<LmSboS>`) |
`0b1_..._<significand>`  | `S` | `1<LmSboS>` (`0b1__11111111__<LmSboS>`) |
`Float.NaN`              | `1` | `01` (`0b0__11111111__1000...`)         |
`Double.NaN`             | `1` | `01` (`0b0__11111111_111__1000...`)     |

##### Related classes

* [FloatWriter.CompressedNaN]
* [FloatReader.CompressedNaN]
* [DoubleWriter.CompressedNaN]
* [DoubleReader.CompressedNaN]

##### Ignoring the sign bit

All `(Float|Double)(Reader|Writer).CompressedNaN` classes have a `boolean` property for omitting the *sign bit*.

```java
new FloatReader.CompressedNaN(significandSize).significandOnly(true);
new DobuleWriter.CompressedNaN(significandSize).significandOnly(false); // default
```

written                  | `S` | bit sequence (read)                    | notes
-------------------------|-----|----------------------------------------|-------
`0b0_..._<significand>`  | `S` | `<LmSboS>` (`0b0__11111111__<LmSboS>`) |
`0b1_..._<significand>`  | `S` | `<LmSboS>` (`0b1__11111111__<LmSboS>`) |
`Float.NaN`              | `1` | `1` (`0b0__11111111__1000...`)         |
`Double.NaN`             | `1` | `1` (`0b0__11111111_111__1000...`)     |

## boolean

Only `1` bit is used for `boolean` values, `0b0` for `false` values and `0b1` for `true` values.

written | bit sequence (read) | notes
--------|---------------------|-------
`false` | `0b0` (`false`)     |
`true`  | `0b1` (`true`)      |

# Reference types

## Class or Interface types

You can use `BitReader<T>` and/or `BitWriter<T>`, which each defines single method, for reading/writing reference types.

As set of predefined schemes are defined, especially for efficiency.

### Compressed ASCII (87%, approximately)

For writing/reading US-ASCII `String`s in a compressed manner.

#### Printable only (85%, approximately)

For writing/reading `String` values of *printable*(`[0x20..0x7E]`) characters in a compressed manner.

### Compressed UTF-8 (72%, approximately)

For writing/reading `String` values of `UTF-8` bytes in a compressed manner.

## Array types

### Compressed count

A scheme is used, internally, for reading/writing the number of elements of an array or a collection whose bit sequence is as following.

#### Equal to `0`

* 1-bit of `1` for denoting a zero count

written  | bit sequence | read | notes
---------|--------------|------|-------
`0`      | `1`          | `0`  | 1 bit

#### Less than or equal to `65536`

* 1-bit(`0`) for denoting a non-zero value
* 1-bit(`1`) for denoting a compressed value
* 4-bits of required number of bits minus 1 for the count value minus 1
* previously written value plus 1 bit(s) for the count value minus 1

 written | bit sequence                 | read    | notes
---------|------------------------------|---------|-------
`1`      | `0_1_0000_0`                 | `1`     | 7 bits, total
`2`      | `0_1_0000_1`                 | `2`     | 7 bits, total
`3`      | `0_1_0001_10`                | `3`     | 8 bits, total
`4`      | `0_1_0001_11`                | `4`     | 8 bits, total
`5`      | `0_1_0010_100`               | `5`     | 9 bits, total
`6`      | `0_1_0010_101`               | `6`     | 9 bits, total
`7`      | `0_1_0010_110`               | `7`     | 9 bits, total
`8`      | `0_1_0010_111`               | `8`     | 9 bits, total
`9`      | `0_1_0011_1000`              | `9`     | 10 bits, total
`65535`  | `0_1_1111_11111111_11111110` | `65535` | 22 bits, total
`65536`  | `0_1_1111_11111111_11111111` | `65536` | 22 bits, total

#### Greater than `65536`

* 1-bit of `0` for denoting a non-zero count
* 1-bit of `0` for denoting an uncompressed count
* 31-bit unsigned int for the count value.

 written     | bit sequence                              | read          | notes
-------------|-------------------------------------------|---------------|-------
`65537`      | `0_0__0000000_00000001_00000000_00000000` | `65537`       | 33 bits
`0x7FFFFFFF` | `0_0__1111111_11111111_11111111_11111111` | `0x7FFFFFFFF` | 33 bits

### Primitive arrays

#### ByteArray(Reader|Writer)

A reader/writer for reading/writing `byte[]` values which each is a base reader/writer for `String(Reader|Writer)`. 

### `T[]`

No classes are bundled for reading/writing generic arrays. Anyone can always use a `List<T>`.

### `List<T>`

See [ListReader], [ListWriter].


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

[DoubleWriter.CompressedZero]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleWriter.CompressedZero.html

[DoubleReader.CompressedZero]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleReader.CompressedZero.html

[DoubleWriter.CompressedInfinity]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleWriter.CompressedInfinity.html

[DoubleReader.CompressedInfinity]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleReader.CompressedInfinity.html

[DoubleWriter.CompressedSubnormal]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleWriter.CompressedSubnormal.html

[DoubleReader.CompressedSubnormal]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleReader.CompressedSubnormal.html

[DoubleWriter.CompressedNaN]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleWriter.CompressedNaN.html

[DoubleReader.CompressedNaN]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/DoubleReader.CompressedNaN.html

[ListWriter]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/ListWriter.html

[ListReader]: https://javadoc.io/doc/com.github.jinahya/bit-io2/latest/com/github/jinahya/bit/io/ListReader.html
