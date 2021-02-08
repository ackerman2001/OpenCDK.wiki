N: Constant.
| Opcode | Explanation                                                                                                           |
| ------ | --------------------------------------------------------------------------------------------------------------------- |
| 0xN000 | Memory[Register[A]] = next 1 byte; skip N bytes; |
| 0xN001 | Memory[Register[A]] = next 2 bytes; skip N bytes; |
| 0xN002 | Memory[Register[A]] = next 4 bytes; skip N bytes; |
| 0xN003 | Memory[Register[A]] = next 8 bytes; skip N bytes; |
| 0x0004 | Register[A] += 1 |
| 0x0005 | Register[B] += 1 |
| 0x0006 | Register[C] += 1 |
