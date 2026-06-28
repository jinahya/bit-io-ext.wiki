# UUID and GUID

`bit-io-ext` provides `java.util.UUID` codecs in addition to the core
`bit-io` byte-array UUID codec.

## Which codec should I use?

| Use case | Codec |
|----------|-------|
| Canonical UUID bytes, network order, RFC 9562 order | `UuidRfc9562.INSTANCE` |
| Microsoft GUID binary fields | `MicrosoftGuid.INSTANCE` |
| Microsoft GUID binary fields while keeping Java-side bytes canonical | `MicrosoftGuidBytes.INSTANCE` |
| Java 1.6-compatible byte-array UUID codec | `com.github.jinahya.bit.io.miscellaneous.UuidRfc9562Bytes.INSTANCE` from core bit-io |

## RFC 9562 UUID order

`UuidRfc9562.INSTANCE` reads and writes `UUID` values as 16 octets:

```text
most-significant 64 bits, then least-significant 64 bits
```

For `01234567-89ab-cdef-0123-456789abcdef`:

```text
01 23 45 67 89 AB CD EF 01 23 45 67 89 AB CD EF
```

Example:

```java
output.writeObject(UuidRfc9562.INSTANCE,
                   UUID.fromString("01234567-89ab-cdef-0123-456789abcdef"));
output.align(1);
```

## Microsoft GUID order

Microsoft GUID binary order stores the first three fields little-endian and the
remaining eight bytes in canonical order.

For `01234567-89ab-cdef-0123-456789abcdef`:

```text
67 45 23 01 AB 89 EF CD 01 23 45 67 89 AB CD EF
```

Example:

```java
output.writeObject(MicrosoftGuid.INSTANCE,
                   UUID.fromString("01234567-89ab-cdef-0123-456789abcdef"));
output.align(1);
```

## Byte-array GUID codec

`MicrosoftGuidBytes.INSTANCE` is useful when the surrounding code already works
with `byte[]`.

The Java value is canonical bytes:

```text
01 23 45 67 89 AB CD EF 01 23 45 67 89 AB CD EF
```

The stream representation is Microsoft GUID order:

```text
67 45 23 01 AB 89 EF CD 01 23 45 67 89 AB CD EF
```

The codec validates that the input array length is exactly
`MicrosoftGuidBytes.LENGTH`.

## Text form is separate

These codecs do not parse or write UUID text. Convert text with
`UUID.fromString(...)` and `UUID.toString()`, then use the binary codec that
matches your format.
