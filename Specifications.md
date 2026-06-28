# Specifications

This page describes the behavior added by `bit-io-ext`. The underlying bit
stream rules, primitive value ranges, alignment, and byte input/output adapters
come from [bit-io](https://github.com/jinahya/bit-io/wiki).

## Module and packages

The Java module is:

```java
module io.github.jinahya.bit.io.ext {
    requires transitive io.github.jinahya.bit.io;

    exports io.github.jinahya.bit.io.ext;
    exports io.github.jinahya.bit.io.ext.miscellaneous;
}
```

The transitive dependency means a modular application that requires
`io.github.jinahya.bit.io.ext` also reads `io.github.jinahya.bit.io`.

## Mapped filter readers

`ExtendedFilterBitReader.mapping(delegate, mapper)` creates a reader that:

1. reads a value from `delegate`;
2. applies `mapper` to the delegated value;
3. returns the mapped value.

```java
final BitReader<Integer> threeBits = input -> input.readInt(true, 3);
final BitReader<String> bracketed =
        ExtendedFilterBitReader.mapping(threeBits, value -> "[" + value + "]");
```

The method rejects a `null` delegate with `NullPointerException("delegate is null")`
and a `null` mapper with `NullPointerException("mapper is null")`.

Mapped readers remain normal `BitReader<T>` instances and can be wrapped with
core helpers such as `BitReaders.nullable(...)` and
`FilterBitReaders.identity(...)`.

## Mapped filter writers

`ExtendedFilterBitWriter.mapping(delegate, mapper)` creates a writer that:

1. applies `mapper` to the original value;
2. writes the mapped value to `delegate`.

```java
final BitWriter<Integer> threeBits = (output, value) -> output.writeInt(true, 3, value);
final BitWriter<String> lengthWriter =
        ExtendedFilterBitWriter.mapping(threeBits, String::length);
```

The method rejects a `null` delegate with `NullPointerException("delegate is null")`
and a `null` mapper with `NullPointerException("mapper is null")`.

Mapped writers remain normal `BitWriter<T>` instances and can be wrapped with
core helpers such as `BitWriters.nullable(...)` and
`FilterBitWriters.identity(...)`.

## UUID codecs

All UUID/GUID codecs are singleton reader/writer instances.

| Class | Value type | Binary order |
|-------|------------|--------------|
| `UuidRfc9562.INSTANCE` | `UUID` | RFC 9562 canonical order. |
| `MicrosoftGuid.INSTANCE` | `UUID` | Microsoft GUID binary order. |
| `MicrosoftGuidBytes.INSTANCE` | `byte[]` | Microsoft GUID binary order on the stream, canonical bytes in the Java value. |

`UuidRfc9562` converts between `UUID` and a 16-byte array using
`UUID.getMostSignificantBits()` followed by `UUID.getLeastSignificantBits()`.
The actual byte-level I/O is delegated to bit-io's
`com.github.jinahya.bit.io.miscellaneous.UuidRfc9562Bytes`.

`MicrosoftGuid` writes the same `UUID` value in Microsoft GUID binary order.
The first three UUID fields are reversed by field:

| Canonical bytes | GUID stream bytes |
|-----------------|-------------------|
| `01 23 45 67` | `67 45 23 01` |
| `89 AB` | `AB 89` |
| `CD EF` | `EF CD` |
| `01 23 45 67 89 AB CD EF` | unchanged |

For the UUID `01234567-89ab-cdef-0123-456789abcdef`:

```text
RFC 9562:       01 23 45 67 89 AB CD EF 01 23 45 67 89 AB CD EF
Microsoft GUID: 67 45 23 01 AB 89 EF CD 01 23 45 67 89 AB CD EF
```

## Alignment

The UUID/GUID codecs write 16 octets. They end on a byte boundary, but the
surrounding bit stream may not. Continue to follow the same rule as core
bit-io: align only where the surrounding format requires padding, and call
`output.align(1)` before consuming the final bytes from a stream-backed output.
