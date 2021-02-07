Opcode table
| Opcode | Explanation                                                                                                           |
| ------ | --------------------------------------------------------------------------------------------------------------------- |
| 0xI000 | Memory[Register[A]] = next 1 byte; skip I bytes |
| 0xI001 | Memory[Register[A]] = next 2 bytes; skip I bytes |
| 0xI002 | Memory[Register[A]] = next 4 bytes; skip I bytes |
| 0xI003 | Memory[Register[A]] = next 8 bytes; skip I bytes |
| 0x0004 | Register[A] += 1 |
| 0x0005 | Register[B] += 1 |
