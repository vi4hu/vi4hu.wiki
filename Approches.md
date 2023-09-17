# Approches

#### Digit Root
To get the minimum single digit of a number
```cpp
int addDigits(int num) {
 if(num == 0)
  return 0;
 else if(num%9 == 0)
  return 9;
 else
  return num%9;
}
```

#### Digit to Binary
To get a binary representation of a nuumber
```py
n = 32
bi = format(n, '08b')
print(bi)
print(int(bi))
```