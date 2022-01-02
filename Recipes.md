<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Table of Contents**

- [How can I use a `byte[]`?](#how-can-i-use-a-byte)
- [How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?](#how-can-i-continuously-readwrite-bits-fromto-readablewritablebytechannel)

<!-- markdown-toc end -->

# How can I use a `byte[]`?

The [`ArrayByteInput`(bit-io)][1] class and the corresponding [`ArrayByteOutput`(bit-io)][2] class have been removed from this module. Instead, you can use [`BufferByteInput`][3] and [`BufferByteOutput`][4] with the array wrapped as a backing array.

Here comes an example of reading bits from an array of bytes.

```java
byte[] array = new byte[2];

BitInput input = BitInputAdapter.of(BufferByteInput.of(ByteBuffer.wrap(array)));
boolean value = input.readBoolean(); // the left most bit of array[0]

BitInput output = BitOutputAdapter.of(BufferByteOutput.of(ByteBuffer.wrap(array)));
output.writeUnsignedInt(9, 257); // 1000 0000 1___ ____
int padded = output.align();     // 1000 0000 1000 0000
assert padded = 7;
```

# How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?

There is, unfortunately, no way to read/write bytes from/to those interfaces. An instance of `ByteBuffer`, as you might already know, have to be involved with.

Here comes an example of reading bits from a `ReadableByteChannel`.

```java
try (ReadableByteChannel channel = open();
     ByteInput byteInput = BufferByteInput.from(() -> channel);
     BitInput bitInput = new BitInputAdapter(() -> byteInput)) {
    int u17 = bitInput.readUnsignedInt(17); // 8 + 8 + 1
    // discards 7 bits so that total number of bits aligns to 3 bytes (24 bits)
    bitInput.align();
}
```

[1]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteInput.html
[2]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteOutput.html
[3]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteInput.html
[4]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteOutput.html
