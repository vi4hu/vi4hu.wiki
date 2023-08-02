## Searching
### Binary search
> Recursive
```py
def bsearch(arr, ele, start=0, end=0):
  if not end:
    end = len(arr) - 1
  if end < start:
    return -1
  mid = (start + end) / 2  # start + (start + end) // 2
  if arr[mid] == ele:
    return mid
  elif arr[mid] > ele:
    return bsearch(arr, ele, start, mid - 1)
  elif arr[mid] < ele:
    return bsearch(arr, ele, mid + 1, end)
```
> sudo code
```txt
FUNC could take arr, element, start, end as param
check IF end < start
  return -1
IF mid IS EQUAL to element
  RETURN mid
IF mid ele IS GREATER than element
  CALL function with end = mid - 1
IF mid ele IS SMALLER than element
  CALL function with start = mid + 1
```
## Sorting