# Description
_Note: If you are unfamiliar with how different number systems work, you should first read through the [Wikipedia page](https://en.wikipedia.org/wiki/Numeral_system) or the [Better Explained article](https://betterexplained.com/articles/numbers-and-bases/)._

A common way of encoding information in puzzle hunts is by using binary numbers. Binary is a way of encoding numbers using two symbols, traditionally 0 and 1. For example, ``10110`` decodes to the number ``1*16 + 0*8 + 1*4 + 1*2 + 0*1 = 22``. Binary is most commonly used in conjunction with [alphanumeric](https://github.com/kcaze/puzzlehunt_resources/wiki/Alphanumeric) or ASCII encodings. To recognize these uses, look for the number of digits in the binary number. 5 digits can encode the numbers 0 to 31 and therefore is a good indication to use alphanumeric. 8 digits signals that ASCII is probably being used.

While binary is the most common form of encoding, ternary (base 3) and hexadecimal (base 16) are also used with reasonably frequency. 3 digit ternary numbers can encode 0 to 26 and should prompt you to try alphanumeric. Hexadecimal is less frequently used in conjunction with alphanumeric. Instead, they are usually either ASCII (2 digits) or a color code (6 digits).

Finally, some puzzles are centered around number bases and involve interpreting numbers in different bases other than base 2, 3, 10, or 16.

# Examples
## Example 1
[What Time Is It?](https://www.collegepuzzlechallenge.com/Puzzles/ViewPuzzle.ashx?id=1351) from the 2016 Microsoft College Puzzle Challenge.
## Example 2
[Oyster Card](http://web.mit.edu/puzzle/www/2014/puzzle/oyster_card/) from the 2014 Mystery Hunt.

_Note: this is a Mystery Hunt puzzle, and it is harder / more involved than most puzzles._