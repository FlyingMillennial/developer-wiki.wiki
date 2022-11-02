In React, it's simple to turn array data into page elements.  Simply map over the elements, returning JSX:

```javascript
    const getDays = () => {
      const days = ["mon", "tue", "wed"]
      return days.map((day) => {
        return (<div>{day}</div>)
      })
    }
```

You can also use filter, forEach, etc.  Slice is an interesting use case, as you can populate an array with JSX elements, then define a function that returns an ordered slice of those elements:

```javascript
    const getItems = () => {
      const itemOne = (<div>One</div>)
      const itemTwo = (<div>Two</div>)
      const itemThree = (<div>Three</div>)
      const items = [itemOne, itemTwo, itemThree]
      return items.slice(0, 2)
    }
```