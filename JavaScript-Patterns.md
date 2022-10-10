# Random Number
To return a random number between 1 and n, do the following:
```typescript
const getRandomNumber = (n:number) => {
    return Math.floor(Math.random() * n) + 1;
}
```