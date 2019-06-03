**Tl;dr: Used to be really bad, now not so bad but still bad**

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

Further improvements, mostly related to code refactoring such as moving castling bits to constants, rewriting a section of piece list updating, and rewriting a section of is_in_check (see commit [#807bbe5](https://github.com/dylanagreen/chrysaora/commit/807bbe512d4899d359eee0f8926d03694eb4f0ef)) resulted in an additional 20kpns speedup:

```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 142718.6580115705
Time: 1.382307
```

Implementing magic bitboards and a proper unmake move to use make-unmake rather than copy-make for checking move legality and removing moves that leave you in check (see commit [#1412f43](https://github.com/dylanagreen/chrysaora/commit/1412f43a2e9d63e964c2c157130dcf76da61f00d)) added another ~3x speedup.

```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 456030.3278972735
Time: 0.432605
```

Implementing attack vectors for a quicker remove_moves_in_check added an additional 2x speedup (see commit [#c1b055c](https://github.com/dylanagreen/chrysaora/commit/c1b055c82e18352cf84be424152d2622710f99f1)):
```
Perft Position 1 depth 4
Number of nodes: 197281
NPS: 828598.4291654415
Time: 0.23809
```