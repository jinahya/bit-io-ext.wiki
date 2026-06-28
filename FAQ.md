# FAQ

## Does this replace bit-io?

No. `bit-io-ext` depends on `bit-io` and adds a small extension layer. Use the
core wiki for `BitInput`, `BitOutput`, primitive values, alignment, byte-array
strings, and core miscellaneous codecs.

## Why are the core packages under `com.github...` while this package is `io.github...`?

The current core `bit-io` APIs are in `com.github.jinahya.bit.io`. The extension
APIs are in `io.github.jinahya.bit.io.ext`. This is intentional in the current
source tree; import both package families when needed.

## Which Java version do I need?

The extension module is built for Java 17+. The core `bit-io` artifact still
targets older Java runtimes.

## Do I need to call `align(1)` after writing a UUID?

When you are done writing to a stream-backed `BitOutput`, yes, call
`output.align(1)` before reading the underlying bytes. UUID/GUID codecs write a
whole 16 bytes, but a preceding field may have left the bit stream unaligned.

## Why does my Microsoft GUID not match the UUID bytes?

Microsoft GUID binary order reverses the first three fields:

```text
01234567-89ab-cdef-0123-456789abcdef
RFC 9562 bytes:       01 23 45 67 89 AB CD EF 01 23 45 67 89 AB CD EF
Microsoft GUID bytes: 67 45 23 01 AB 89 EF CD 01 23 45 67 89 AB CD EF
```

Use `UuidRfc9562.INSTANCE` for canonical UUID bytes and
`MicrosoftGuid.INSTANCE` for Microsoft GUID binary fields.

## Can mapped filters validate values?

They can, but only if the mapper does it. `mapping(...)` simply applies the
function and delegates. If the delegate only accepts a bounded range, the mapper
should check or normalize values before returning them.
