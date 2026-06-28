# Getting Started

## Requirements

- Java **17** or later.
- A build tool that can resolve Maven Central artifacts.
- Familiarity with the core `bit-io` model: `ByteInput`/`ByteOutput` at the
  byte layer and `BitInput`/`BitOutput` at the bit layer.

See the [bit-io Getting Started page](https://github.com/jinahya/bit-io/wiki/Getting-Started)
for the base API.

## Add the dependency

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

Replace `VERSION` with the latest published version from
[Maven Central](https://central.sonatype.com/artifact/io.github.jinahya/bit-io-ext).

## First round-trip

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

final BitInput input = BitInputs.from(new ByteArrayInputStream(baos.toByteArray()));
final UUID decoded = input.readObject(UuidRfc9562.INSTANCE);
input.align(1);
```

`UuidRfc9562.INSTANCE` is both a `BitReader<UUID>` and a `BitWriter<UUID>`,
so it can be passed directly to core `readObject(...)` and `writeObject(...)`.

## Where to go next

- [[UUID and GUID]] for UUID byte-order details.
- [[Mapped Filters]] for adapting existing readers and writers with functions.
- [[Recipes]] for copyable snippets.
- [bit-io wiki](https://github.com/jinahya/bit-io/wiki) for core bit I/O rules.
