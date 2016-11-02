# Syntax
```c
struct KettleMessage {
    char Size[8];
    JSON KettlePacket;
};
```

# Members
## Size
> A string that contains the size of [KettlePacket](./KettlePacket) in byte.
> 
> The accepted characters are 0-9, space, \r, \n.
> 
> The server should discard any non number character in either end, and convert the string into an unsigned integer.

## KettlePacket
> A JSON object that carries the information.
> 
> See [KettlePacket](./KettlePacket) for detailed explanation.

# Remarks
In Kettle v1, Size is defined as an unsigned int32 in little-endian. This may be difficult for some language to output binary data in correct endianness.

When discarding \r and \n, one should not assume there is a specific order for them to come, as different systems may use different character(s) as their newline character.

Newlines are allowed on both end to create visually separated packet for debugging.