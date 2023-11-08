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

## Sorting

## Array
1. Move all Zeros to the end of the array