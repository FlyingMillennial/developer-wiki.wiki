# Random number
To return a random number between 1 and n, do the following:
```typescript
const getRandomNumber = (n:number) => {
    return Math.floor(Math.random() * n) + 1;
}
```

# Sorting an array of objects by key
To sort an array of objects by key, you can use the `Array.sort` function with a comparator argument:
```typescript
const sortObjectArrayByKey = (inputList: Array<any>, keyToSortBy: string, ascending:boolean = true) => {
    const listToSort = [...inputList];
    listToSort.sort((a, b) => {
        if (a[keyToSortBy] < b[keyToSortBy]) {
            return ascending ? -1 : 1;
          }
          if (a[keyToSortBy] > b[keyToSortBy]) {
            return ascending ? 1 : -1;
          }
          return 0;
    })
    return listToSort;
}
```

# Creating a new array to avoid mutating the old one
Sometimes you want to do some work on an array, but you don't want to change the original; you want a copy.  You can use the spread operator for that:

```typescript
const myArrayFunction = (inputArray) => {
     const arrayToDoWorkOn = [...inputArray];
     // Now we do what we want without modifying the original input...
     return arrayToDoWorkOn;
}
```