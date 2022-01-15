<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Table of Contents**

- [How can I use a `byte[]`?](#how-can-i-use-a-byte)
- [How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?](#how-can-i-continuously-readwrite-bits-fromto-readablewritablebytechannel)

<!-- markdown-toc end -->

# Bit I/O

## How can I read/write non-primitive values?

You can use your own `Bit(Reader|Writer)<T>`.

```java
class User {
    int age;

    String name;
}

class UserWriter implements BitWriter<User> {
    @Override
    public void write(BitOutput output, User value) throws IOException {
        output.writeUnsignedInt(7, value.age); // 0 - 127
        byte[] bytes = value.name.getBytes(StandardCharsets.UTF_8);
        output.writeUnsignedInt(Integer.SIZE, bytes.length);
        for (int i = 0; i < bytes.length; i++) {
            output.writeByte8(bytes[i]);
        }
    }
}

class UserReader implements BitReader<User> {
    @Override
    public User read(BitInput input) throws IOException {
        User value = new User();
        value.age = input.readUnsignedInt(7);
        byte[] bytes = new byte[input.readUnsignedInt(Integer.SIZE)];
        for (int i = 0; i < bytes.length; i++) {
            bytes[i] = input.readByte8();
        }
        value.name = new String(bytes, StandardCharsets.UTF_8);
        return value;
    }
}
```

## Do we have another way for reading/writing `String`s?

Yes we do. We can simplify above `User(Reader|Writer)` with `String(Reader|Writer)`.

```java
class UserWriter implements BitWriter<User> {
    @Override
    public void write(BitOutput output, User value) throws IOException {
        output.writeUnsignedInt(7, value.age); // 0 - 127
        nameWriter.write(output, value.name);
    }
    BitWriter<String> nameReader
            = new StringWriter(new ByteArrayWriter(Integer.SIZE, Byte.SIZE), UTF_8);
}

class UserReader implements BitReader<User> {
    @Override
    public User read(BitInput input) throws IOException {
        User value = new User();
        value.age = input.readUnsignedInt(7);
        value.name = nameReader.read(input);
        return value;
    }
    BitReader<String> nameReader
            = new StringReader(new ByteArrayReader(Integer.SIZE, Byte.SIZE), UTF_8);
}
```

# Byte I/O

# How can I read/write an existing `byte[]`?

The [`ArrayByteInput`(bit-io)][1] class and the corresponding [`ArrayByteOutput`(bit-io)][2] class have been removed from this module. Instead, you can use [`BufferByteInput`][3] and [`BufferByteOutput`][4] with the array wrapped as a backing array.

Here comes an example of reading/writing bits from/to an array of bytes.

```java
byte[] array = new byte[2];

BitInput input = BitInputAdapter.of(BufferByteInput.of(ByteBuffer.wrap(array)));
boolean value = input.readBoolean(); // the left most bit of array[0]

BitInput output = BitOutputAdapter.of(BufferByteOutput.of(ByteBuffer.wrap(array)));
output.writeUnsignedInt(9, 257); // 1000 0000 1___ ____
int padded = output.align();     // 1000 0000 1000 0000
assert padded = 7;
```

# How can I read/write byte arrays on the fly?

You can use `ByteArray(Reader|Writer)` with two predefined values, one for the `length` of the array and the other for the `length` of each element.

```java
int lengthSize = Integer.SIZE - 1; // 31-bit for the lenght of each array
int elementSize = Byte.SIZE;       // 8-bit for each element in an array

byte[] expected = new byte[] {0x00, 0x01};

ByteArrayWriter writer = new ByteArrayWriter(lengthSize, elementSize);
output.writeObject(writer, expected);

ByteArrayReader reader = new ByteArrayReader(lengthSize, elementSize);
byte[] actual = input.readObject(reader);
```

# How can I continuously read/write bits from/to `(Readable|Writable)ByteChannel`?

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
