**Tl;dr: Bad**

The following page is a documentation of Chrysaora's results on the perft tests, to give a sense of how fast the move generation is.

The initial move generation code, run on the start position of the board can do the following:
```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 27857.0761881806
Time: 7.081899
```

After removing a concatenate and passing the move list around, recording the en passant target square a la Laser and replacing the castling rights table with a bitwise uint8 representation (see commit [#cbf235b](https://github.com/dylanagreen/chrysaora/commit/cbf235bd790a2864b44b3b4a7130de59a672b885) for the code state at this point), Chrysaora was able to achieve the following results:

```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 34498.91317083066
Time: 5.71847
```

After implementing a piece list for faster piece lookup (with much time and effort, see commit [#daeebd4](https://github.com/dylanagreen/chrysaora/commit/daeebd4acb4d557b5c58dc62342b7d0ced1448ad)) I achieved a 4x speed up to the following:

```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 122212.3999610964
Time: 1.614247
```