# Mapped Filters

Core bit-io already has `FilterBitReader<T, U>` and `FilterBitWriter<T, U>`
base classes. `bit-io-ext` adds static `mapping(...)` factories so Java 8+
code can compose simple conversions without writing anonymous subclasses.

## Reader mapping

```java
final BitReader<Integer> source = input -> input.readInt(true, 3);

final BitReader<String> reader =
        ExtendedFilterBitReader.mapping(source, value -> "value-" + value);

final String value = input.readObject(reader);
```

The delegate reads `Integer`; the mapper converts that integer to `String`.
Mappings can be nested:

```java
final BitReader<String> reader =
        ExtendedFilterBitReader.mapping(
                ExtendedFilterBitReader.mapping(source, value -> value + 4),
                Object::toString);
```

## Writer mapping

```java
final BitWriter<Integer> sink =
        (output, value) -> output.writeInt(true, 3, value);

final BitWriter<String> writer =
        ExtendedFilterBitWriter.mapping(sink, String::length);

output.writeObject(writer, "abcd");
```

The mapper runs before the delegate writer, so the string `"abcd"` is converted
to the integer `4`, then written by `sink`.

Writer mappings can also be nested. The inner mapping is closest to the
delegate:

```java
final BitWriter<StringBuilder> writer =
        ExtendedFilterBitWriter.mapping(
                ExtendedFilterBitWriter.mapping(sink, String::length),
                Object::toString);
```

## Compatibility with core helpers

Mapped filters are ordinary core interfaces:

```java
final BitReader<String> nullableReader = BitReaders.nullable(reader);
final BitWriter<String> nullableWriter = BitWriters.nullable(writer);
```

They can also be wrapped with `FilterBitReaders.identity(...)` and
`FilterBitWriters.identity(...)`.

## Validation

The mapper is responsible for producing values accepted by the delegate. For
example, a delegate that writes a 3-bit unsigned integer accepts only `0`
through `7`; mapping a longer string to `String::length` should be guarded if
longer input is possible.
