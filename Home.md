# bit-io-ext

**bit-io-ext** is the Java 17+ extension module for
[bit-io](https://github.com/jinahya/bit-io). It does not replace the core
bit-level input/output model. Instead, it adds small Java 8+ conveniences and
`java.util.UUID` codecs on top of the core `BitReader<T>` / `BitWriter<T>`
interfaces.

```java
final var value = UUID.fromString("01234567-89ab-cdef-0123-456789abcdef");

final var baos = new ByteArrayOutputStream();
final BitOutput output = BitOutputs.from(baos);
output.writeObject(UuidRfc9562.INSTANCE, value);
output.align(1);

final BitInput input = BitInputs.from(new ByteArrayInputStream(baos.toByteArray()));
final UUID decoded = input.readObject(UuidRfc9562.INSTANCE);
```

- **Maven Central:** [`io.github.jinahya:bit-io-ext`](https://central.sonatype.com/artifact/io.github.jinahya/bit-io-ext)
- **Core dependency:** [`io.github.jinahya:bit-io`](https://central.sonatype.com/artifact/io.github.jinahya/bit-io)
- **License:** Apache License 2.0
- **Runtime:** Java **17** or later
- **JPMS module:** `io.github.jinahya.bit.io.ext`
- **Javadoc:** https://javadoc.io/doc/io.github.jinahya/bit-io-ext

## What this module contains

| Area | Classes | What they do |
|------|---------|--------------|
| mapped filters | `ExtendedFilterBitReader`, `ExtendedFilterBitWriter` | Build value-mapping readers and writers from lambdas/functions. |
| UUID bytes | `UuidRfc9562` | Read/write `java.util.UUID` in RFC 9562 canonical 16-octet byte order. |
| Microsoft GUID bytes | `MicrosoftGuid`, `MicrosoftGuidBytes` | Read/write GUID binary order where the first three fields are little-endian. |

## Documentation

| Page | What it covers |
|------|----------------|
| [[Getting Started]] | Add the dependency and run a UUID round-trip. |
| [[Mapped Filters]] | Compose readers and writers with `mapping(...)`. |
| [[UUID and GUID]] | RFC 9562 UUID order, Microsoft GUID order, and byte-level details. |
| [[Specifications]] | Extension API surface and binary behavior. |
| [[Recipes]] | Common usage snippets. |
| [[FAQ]] | Common mistakes and compatibility notes. |

For byte sources/sinks, primitive bit methods, alignment, object codecs, and
the core miscellaneous codecs, use the [bit-io wiki](https://github.com/jinahya/bit-io/wiki).
