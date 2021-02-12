## Hints for RiSC16 Labs 1 and 2

4. What happens to the value (in base 10) of a number when you shift it to the left? What's `4<<1`? `5<<1`?

5. You need to use a [mask to select a bit](https://en.wikipedia.org/wiki/Mask_(computing)), don't forget you can use `MOVI`
at any point in your code, and also remember that [`NAND` is magic](https://en.wikipedia.org/wiki/NAND_logic)!

6. Can't you use the previous questions to do that?

7. Use your previous answers to compute the carry, how does the carry of an addition work? Which are the bits of the operands and the result 
that fully determine the value of the carry bit? Look at the following examples on 2 bits (with the carry bit between parenthesis), especially the highlighted bits.

**1**0 + **1**0 = (1)**0**0

**0**1 + **0**1 = (0)**1**

**1**1 + **0**1 = (1)**0**0

**1**0 + **0**1 = (0)**1**1

8. Like other previous questions, use your previous answers.

9. How does multiplication work? Are there [multiple ways to carry a multiplication](https://en.wikipedia.org/wiki/Multiplication_algorithm)?