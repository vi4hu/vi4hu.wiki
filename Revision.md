## Patterns

1.
```sh
    *    
   ***   
  *****  
 ******* 
*********
```
SC:
```
LOOP n - 1 to 0 as r:
  LOOP 0 to n * 2 - 1 as c:
    if (n * 2 - 1) - r - 1 < c:
      print " "
    elif c >= r:
      print "*"
    else:
      print " "
```

2.
```sh
*********
 ******* 
  *****  
   ***   
    *
```
SC:
```
LOOP 0 to n - 1 as r:
  LOOP 0 to n * 2 - 1 as c:
    if (n * 2 - 1) - r - 1 < c:
      print " "
    elif c >= r:
      print "*"
    else:
      print " "    
```

## Math

1. Find the number that appears once, and the other numbers twice
> [XOR](maths#xor)
```
Assume the given array is: [4,1,2,1,2]
XOR of all elements = 4^1^2^1^2
      = 4 ^ (1^1) ^ (2^2)
      = 4 ^ 0 ^ 0 = 4^0 = 4
Hence, 4 is the single element in the array.
```
2. Count digits in a number
> [Logn](maths#logn)
```
n = 12345
log10(12345) = 4.091
Integral part of 4.091 is 4 and 4 + 1 =  5 which is also the number of digits in 12345  
```
## Sorting

## Array
1. Move all Zeros to the end of the array while maintaining order