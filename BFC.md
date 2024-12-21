Any file which has the first four bytes of `BFC1` is encrypted. It's just zlib. This code will decrypt.


```
public static byte[] Unpack(byte[] contents)
{
    using var input = new MemoryStream(contents);
    input.Seek(8, SeekOrigin.Begin);

    if (input.ReadByte() != 0x78 || input.ReadByte() != 0x9C)
        throw new Exception("Incorrect zlib header");

    using var deflateStream = new DeflateStream(input, CompressionMode.Decompress);
    using var output = new MemoryStream();
    deflateStream.CopyTo(output);
    return output.ToArray();
}
```
