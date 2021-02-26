Base64 encode a complete `main.zig` file (with `pub fn main()` function) and append to the 
URL `https://zig.run/snippet/#` to create a complete link. The zig.run snippet runner will 
automatically run the Zig code after the snippet loads.

[RUN Hello World](https://zig.run/snippet/#Ly8hIEhlbGxvIFdvcmxkCi8vIQpjb25zdCBzdGQgPSBAaW1wb3J0KCJzdGQiKTsKY29uc3QgcHJpbnQgPSBzdGQuZGVidWcucHJpbnQ7CgpwdWIgZm4gbWFpbigpICF2b2lkIHsKICAgIHByaW50KCJ7fVxuIiwgLnsiaGVsbG8gd29ybGQhIn0pOwp9)

```zig
//! Hello World
//!
const std = @import("std");
const print = std.debug.print;

pub fn main() !void {
    print("{}\n", .{"hello world!"});
}
```