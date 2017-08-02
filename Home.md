morty-chess Wiki

## Automated Testing Notes
- symmetry tests for evaluation functions ([here](https://chessprogramming.wikispaces.com/Debugging))
- run through tactical tests ([WAC](https://chessprogramming.wikispaces.com/Win+at+Chess)) at 5 seconds / move
- "Whenever you add some non-trivial new function to your program, try to write two versions: One which is very slow and stupid, but almost certainly correct, and one which is highly optimized. Verify on a huge number of positions that they give the same results. Remove the slow version only when you feel 100% sure that the fast version is correct."
- "Check the quality of your move ordering by measuring how often a beta cutoff occurs on the first move, and the frequencies with which the 1st, 2nd, 3rd, ... move turns out to be best at PV nodes"
- Use [LOS](https://chessprogramming.wikispaces.com/LOS+Table) table when conducting tournament testing
