## Insertion Sort

### What is it?

The insertion sort method is a way of sorting arrays, basically by dividing it into two different sections - sorted, and unsorted. From there, you compare what is sorted against what is unsorted, and swap index positions as you go along.


### Visual

![Sort In Progress](https://miro.medium.com/max/1842/1*czZE-s6N2oMmbBXzWpvz6w.png)


### Pseudo Code


```JavaScript
  InsertionSort(int[] arr)
  
    FOR i = 1 to arr.length
    
      int j <-- i - 1
      int temp <-- arr[i]
      
      WHILE j >= 0 AND temp < arr[j]
        arr[j + 1] <-- arr[j]
        j <-- j - 1
        
      arr[j + 1] <-- temp
```

### Algorithm

```JavaScript
function insertionSort(arr){
 for(let i = 1 ; i < arr.length ; i++){
   console.log('i =',i);
   let j = i - 1;
   console.log('j =',j);
   let temp = arr[i];
   console.log('temp =',temp);
   while( j >= 0 && temp < arr[j]){
     console.log('j =', j , j>=0);
     console.log('temp=',temp, temp<arr[j]);
     arr[j + 1] = arr[j];
     console.log(arr[j+1]);
     j = j - 1;
     console.log(j);
     arr[j + 1] = temp;
     console.log(arr[j+1]);
   }
 }
 return arr;
}
insertionSort([9,8,7,6]);
```


### Readings and Resources

#### Watch

* [Geeks for Geeks](https://www.youtube.com/watch?v=OGzPmgsI-pQ)

#### Read

* 