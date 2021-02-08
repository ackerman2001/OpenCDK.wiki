N: 4-bits Constant.
Data is stored in little-endian format
| Opcode | Explanation                                                                                                           |
| ------ | --------------------------------------------------------------------------------------------------------------------- |
| 0xNN00 | Memory[Register[N]] = next 1 byte; skip N bytes; |
| 0xNN01 | Memory[Register[N]] = next 2 bytes; skip N bytes; |
| 0xNN02 | Memory[Register[N]] = next 4 bytes; skip N bytes; |
| 0xNN03 | Memory[Register[N]] = next 8 bytes; skip N bytes; |
| 0xN004 | Register[N] += 1; |
| 0xN005 | Register[N] -= 1; |
| 0xNN06 | Register[N] = Register[N]; |
| 0xNN07 | Register[N] = Memory[Register[N]]; |
| 0xNN08 | Register[N] += Register[N]; |
| 0xNN09 | Register[N] -= Register[N]; |
| 0xNN0A | Register[N] *= Register[N]; |
| 0xNN0B | Register[N] /= Register[N]; |
| 0xNN0C | Register[N] ^= Register[N]; |
| 0xNN0D | Register[A] = NN; |
| 0xNN0E | Register[B] = NN; |
| 0xN00F | Jump to location Memory[Register[N]]; |
| 0xNNFF | Print(Memory[Register[N]], Register[N](size in byte)) with new line |
