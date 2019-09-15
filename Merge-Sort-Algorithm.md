## Merge Sort

### What is it?

The merge sort method is frequently referred to as a "Divide and Conquer" method. In taking an array that is all jumbled, things become easier to sort into proper order if you divide the array into two sections - left side and right side. Then, once you sort these two separate arrays, it becomes easier to merge them together and sort as you go. 

### Visual

![Merge Sort](https://camo.githubusercontent.com/c9d3bf4590b7284596375ffa0cd98ee62699a757/68747470733a2f2f776562646f63732e63732e75616c62657274612e63612f253745686f6c74652f5432362f4c65637475726536466967362e676966)

### Pseudo Code

```JavaScript
ALGORITHM Mergesort(arr)
    DECLARE n <-- arr.length
           
    if n > 1
      DECLARE mid <-- n/2
      DECLARE left <-- arr[0...mid]
      DECLARE right <-- arr[mid...n]
      // sort the left side
      Mergesort(left)
      // sort the right side
      Mergesort(right)
      // merge the sorted left and right sides together
      Merge(left, right, arr)

ALGORITHM Merge(left, right, arr)
    DECLARE i <-- 0
    DECLARE j <-- 0
    DECLARE k <-- 0

    while i < left.length && j < right.length
        if left[i] <= right[j]
            arr[k] <-- left[i]
            i <-- i + 1
        else
            arr[k] <-- right[j]
            j <-- j + 1
            
        k <-- k + 1

    if i = left.length
       set remaining entries in arr to remaining values in right
    else
       set remaining entries in arr to remaining values in left
```

### Algorithm

```JavaScript
function mergeSort(arr) {
  // if the array is 1 number return array
  if (arr.length < 2) return arr;
  
  // set the mid point to the length of the array div by 2, rounded down
  const mid = Math.floor(arr.length / 2);
  
  // create left/right slice of array from first index through mid
  const leftArray = arr.slice(0, mid);
  const rightArray = arr.slice(mid);
  
  // function called merge that accepts slices
  const merge = (leftArray, rightArray) => {
    // initialize an empty array to holdt he result
    const mergedArray = [];
    
    // set leftIndex and rightIndex to a 0 to track indexes as we sort
    let leftIndex = 0;
    let rightIndex = 0;
    
    // while leftIndex & rightIndex are shorter than the length of their arrays
    // push the smaller value and increment index of that array
    while (leftIndex < leftArray.length && rightIndex < rightArray.length) {
      // if leftArray item < rightArray item
      if (leftArray[leftIndex] < rightArray[rightIndex]) {
        // push item to mergedArray and increment
        mergedArray.push(leftArray[leftIndex]);
        leftIndex++;
        continue;
      }
      // right is smaller
      mergedArray.push(rightArray[rightIndex]);
      rightIndex++;
    }
    // concatenate sorted array slices and return the result
    return mergedArray.concat(leftArray.slice(leftIndex)).concat(rightArray.slice(rightIndex));
  }
  return merge(mergeSort(leftArray), mergeSort(rightArray));
}


mergeSort([34, 203, 3, 746, 200, 984, 198, 764, 9,1, 6, 3, 2, 4, 7]);
```

### Readings and Resources

#### Watch

* 

#### Read

* 