Data is stored in little-endian format
| Opcode | Explanation                                                                                                           |
| ------ | --------------------------------------------------------------------------------------------------------------------- |
| 0x01 | Memory[Register[N]] = next 1 byte; skip N bytes; |
| 0x02 | Memory[Register[N]] = next 2 bytes; skip N bytes; |
| 0x03 | Memory[Register[N]] = next 4 bytes; skip N bytes; |
| 0x04 | Memory[Register[N]] = next 8 bytes; skip N bytes; |
| 0x05 | Register[N] += 1; |
| 0x06 | Register[N] -= 1; |
| 0x07 | Register[N] = Register[N]; |
| 0x08 | Register[N] = Memory[Register[N]]; |
| 0x09 | Register[N] += Register[N]; |
| 0x0A | Register[N] -= Register[N]; |
| 0x0B | Register[N] *= Register[N]; |
| 0x0C | Register[N] /= Register[N]; |
| 0x0D | Register[N] ^= Register[N]; |
| 0x0E | Register[A] = NN; |
| 0x0F | Register[B] = NN; |
| 0x10 | Jump to location Memory[Register[N]]; |
| 0x11 | Print(next Register[N] bytes); skip Register[N] bytes; |
