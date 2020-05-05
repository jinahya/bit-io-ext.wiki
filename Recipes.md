# Recipes

## How can I use a `byte[]`?

The [`ArrayByteInput`(bit-io)][1] and corresponding [`ArrayByteOutput`(bit-io)][2] class have been removed from this module. Instead, you can use [`BufferByteInput`][3] and [`BufferByteOutput`][4] with the array wrapped as a backing array.

Here comes an example of reading bits from an array of bytes.

```java
byte[] array = new byte[5]; // or whatever.
BitInput input = BitInputAdapter.of(BufferByteInput.of(ByteBuffer.wrap(array)));
boolean value = input.readBoolean(); // the left most bit of array[0]
```

## How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?

There is, unfortunately, no way to read/write bytes from/to those interfaces. An instance of `ByteBuffer`, as you might already know, have to be involved with.

Here comes an example of reading bits from a `ReadableByteChannel`.

```java
// an eager style.
try (ReadableByteChannel channel = open()) {
    // uses 1-capacity byte buffer internally.
    ByteInput byteInput = BufferByteInput.of(channel);
    BitInput bitInput = BitInputAdapter.of(byteInput);
}
```

And here comes another example of writing bits to a `WritableByteChannel`.

```java
// a lazy style.
BitOutput output = new BitOutputAdapter(() -> {
    return new BufferByteOutput(() -> ByteBuffer.allocate(1)) {
    }
});
```

[1]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteInput.html
[2]: https://javadoc.io/doc/com.github.jinahya/bit-io/latest/com/github/jinahya/bit/io/ArrayByteOutput.html
[3]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteInput.html
[4]: https://javadoc.io/static/com.github.jinahya/bit-io2/0.0.1/index.html?com/github/jinahya/bit/io/ArrayByteOutput.html