Data is stored in little-endian format
| Opcode | Explanation                                      | Takes byte |
| ------ | ------------------------------------------------ | ---------- |
| 0x00 | mov R[A], b1b2b3b4b5b6b7b8 | 9 |
| 0x01 | mov R[B], b1b2b3b4b5b6b7b8 | 9 |
| 0x02 | mov R[C], b1b2b3b4b5b6b7b8 | 9 |
| 0x03 | mov R[D], b1b2b3b4b5b6b7b8 | 9 |
| 0x04 | mov R[E], b1b2b3b4b5b6b7b8 | 9 |
| 0x05 | mov R[F], b1b2b3b4b5b6b7b8 | 9 |
| 0x06 | mov memory[R[A]], b1b2b3b4b5b6b7b8 | 9 |
| 0x07 | mov memory[R[B]], b1b2b3b4b5b6b7b8 | 9 |
| 0x08 | mov memory[R[C]], b1b2b3b4b5b6b7b8 | 9 |
| 0x09 | mov memory[R[D]], b1b2b3b4b5b6b7b8 | 9 |
| 0x0A | mov memory[R[E]], b1b2b3b4b5b6b7b8 | 9 |
| 0x0B | mov memory[R[F]], b1b2b3b4b5b6b7b8 | 9 |
| 0x0C | | |
| 0x0D | | |
| 0x0E | | |
| 0x0F | | |
| 0x10 | | |
| 0x11 | | |
| 0xFF | print string from address R[A] in the memory. It's terminated by 0-byte | 1 |
