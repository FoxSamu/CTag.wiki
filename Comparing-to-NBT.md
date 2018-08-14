CTag is based on NBT, but the format is not even similar to it. The differences are listed here.

# The differences
- NBT has named tags (as the name says). That adds useless strings on nameless tags. Names are only useful in compounds.
- NBT has a List tag that only supports one type (like Java arrays). CTag provides a similar Array tag that supports any type.
- NBT has only two native arrays: int and byte arrays. CTag provides an array variant for any numeric, string and boolean tag.
- NBT has no boolean support. It uses a byte either. That stores a byte per boolean in a byte array. CTag provides a boolean array that puts 8 booleans in one byte.
- NBT has no support for null.
- NBT requires a compound as root tag. CTag allows every tag.

In short, CTag is much more optimized than NBT. GZip is currently not supported but compression support is planned and added in the next version.