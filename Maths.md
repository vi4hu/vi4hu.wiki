# Mathematics & Programming Relations
## SQRT
- Pythagorean theorem: This theorem states that in a right triangle, the square of the length of the hypotenuse is equal to the sum of the squares of the lengths of the other two sides. It can be used to find the distance between two points in a two-dimensional plane, which is the hypotenuse of a right triangle formed by the two points and the origin

      h^2 = p^2 + b^2
- Quadratic formula: This formula is used to find the roots of a quadratic equation of the form ax^2 + bx + c = 0. The roots are given by (-b ± sqrt(b^2 - 4ac)) / 2a. It can be used to solve problems that involve finding the roots of a quadratic equation, such as finding the maximum or minimum value of a quadratic function
- Sum of squares formula: This formula states that the sum of the squares of the first n natural numbers is given by n(n+1)(2n+1)/6. It can be used to find the sum of squares of a given sequence of numbers
- Given the lengths of two sides of a triangle and the angle between them, find the length of the third side. (Solution: Use the law of cosines to calculate the length.)

      c^2 = a^2 + b^2 - 2ab cos(C)

### Logn
- Use logarithm base 10 to count the number of digits. As the number of digits in an integer = the upper bound of log10(n).

### XOR
**Properties**
- XOR of two same numbers is always 0 i.e. a ^ a = 0. ←Property 1.
- XOR of a number with 0 will result in the number itself i.e. 0 ^ a = a.  ←Property 2

### GCD
```
GCD(a, b):
  if b == a:
    return a;
  return GCD(b, a%b)
```