<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Table of Contents**

- [How can I use a `byte[]`?](#how-can-i-use-a-byte)
- [How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?](#how-can-i-continuously-readwrite-bits-fromto-readablewritablebytechannel)

<!-- markdown-toc end -->

# How can I read/write non-primitive values?

You can use your own `Bit(Reader|Writer)<T>`.

```java
class User {

    @NotNull String name;

    @Max(127) @PositiveOrZero int age;
}

class UserProcessor implements BitReader<User>, BitWriter<User> {

    @Override
    public User read(BitInput input) throws IOException { // BitReader<User>
        User value = new User();
        value.name = nameReader.read(input);
        value.age = input.readInt(true, 7); // 0 - 127
        return value;
    }

    @Override
    public void write(BitOutput output, User value) throws IOException { // BitWriter<User>
        nameWriter.write(output, value.name);
        output.writeInt(true, 7, value.age);
    }

    BitReader<String> nameReader = StringReader.compressedUtf8();
    BitWriter<String> nameWriter = StringWriter.compressedUtf8();
}
```

# How can I use bigger buffer for reading/writing bits from/to `(Readable|Writable)ByteChannel`?

There is, unfortunately, no way to read/write bytes directly from/to these interfaces. An instance of `ByteBuffer`, as you might already know, have to be involved with.

Here comes an example of reading bits from a `ReadableByteChannel`.

```java
try (ReadableByteChannel channel = open();
     ByteInput byteInput = BufferByteInput.adapting(channel);
     BitInput bitInput = BitInputAdapter.of(byteInput)) {
    int u17 = bitInput.readUnsignedInt(17); // 8 + 8 + 1
    int discarded = bitInput.align();
    assert discarded == 7;
}
```

[1]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteInput.html
[2]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteOutput.html
[3]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteInput.html
[4]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteOutput.html
