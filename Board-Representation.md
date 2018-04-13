Each node on the search tree is made up of 268 bytes:

- 256 bytes: Board state
- 1 byte: Side to move
- 1 byte: En passant rights
- 1 byte: Castling rights
- 1 byte: unused (C struct padding)
- 4 bytes: Half move clock
- 4 bytes: Full move number