# Recipes

## Add the dependency

Use the latest published version from
[Maven Central](https://central.sonatype.com/artifact/io.github.jinahya/bit-io-ext).

```xml
<dependency>
    <groupId>io.github.jinahya</groupId>
    <artifactId>bit-io-ext</artifactId>
    <version>VERSION</version>
</dependency>
```

```groovy
implementation 'io.github.jinahya:bit-io-ext:VERSION'
```

The extension depends on `bit-io`; Maven and Gradle resolve that dependency
transitively.

## Write and read an RFC 9562 UUID

```java
import com.github.jinahya.bit.io.BitInput;
import com.github.jinahya.bit.io.BitInputs;
import com.github.jinahya.bit.io.BitOutput;
import com.github.jinahya.bit.io.BitOutputs;
import io.github.jinahya.bit.io.ext.miscellaneous.UuidRfc9562;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.util.UUID;

final UUID value = UUID.fromString("01234567-89ab-cdef-0123-456789abcdef");

final ByteArrayOutputStream baos = new ByteArrayOutputStream();
final BitOutput output = BitOutputs.from(baos);
output.writeObject(UuidRfc9562.INSTANCE, value);
output.align(1);

final byte[] encoded = baos.toByteArray();

final BitInput input = BitInputs.from(new ByteArrayInputStream(encoded));
final UUID decoded = input.readObject(UuidRfc9562.INSTANCE);
input.align(1);
```

Expected bytes:

```text
01 23 45 67 89 AB CD EF 01 23 45 67 89 AB CD EF
```

## Write and read a Microsoft GUID

```java
import io.github.jinahya.bit.io.ext.miscellaneous.MicrosoftGuid;

final UUID value = UUID.fromString("01234567-89ab-cdef-0123-456789abcdef");

output.writeObject(MicrosoftGuid.INSTANCE, value);
output.align(1);

final UUID decoded = input.readObject(MicrosoftGuid.INSTANCE);
input.align(1);
```

Expected stream bytes:

```text
67 45 23 01 AB 89 EF CD 01 23 45 67 89 AB CD EF
```

Use this codec for binary GUID fields used by many Microsoft-oriented file
formats and protocols. Do not use it for the canonical text form of a UUID.

## Work with GUID bytes directly

`MicrosoftGuidBytes.INSTANCE` reads and writes `byte[]` values. The Java-side
array is always in RFC 9562 canonical order; the codec reverses the first three
fields only at the I/O boundary.

```java
import io.github.jinahya.bit.io.ext.miscellaneous.MicrosoftGuidBytes;

final byte[] canonical = {
        0x01, 0x23, 0x45, 0x67,
        (byte) 0x89, (byte) 0xAB,
        (byte) 0xCD, (byte) 0xEF,
        0x01, 0x23,
        0x45, 0x67, (byte) 0x89, (byte) 0xAB, (byte) 0xCD, (byte) 0xEF
};

output.writeObject(MicrosoftGuidBytes.INSTANCE, canonical);
output.align(1);

final byte[] back = input.readObject(MicrosoftGuidBytes.INSTANCE);
```

The array length must be `MicrosoftGuidBytes.LENGTH`, which is 16.

## Map an existing reader

Use a mapped reader when the binary representation already has a reader and
the domain type is a pure conversion from that value.

```java
final BitReader<Integer> threeBitInteger = input -> input.readInt(true, 3);
final BitReader<String> labelReader =
        ExtendedFilterBitReader.mapping(threeBitInteger, value -> "level-" + value);

final String label = input.readObject(labelReader);
```

## Map an existing writer

Use a mapped writer when the domain type can be converted before delegation.

```java
final BitWriter<Integer> threeBitInteger =
        (output, value) -> output.writeInt(true, 3, value);
final BitWriter<String> lengthWriter =
        ExtendedFilterBitWriter.mapping(threeBitInteger, String::length);

output.writeObject(lengthWriter, "abcd");
```

The writer above emits the integer `4` using three bits. Validate mapped values
before writing when the delegate has a bounded range.
