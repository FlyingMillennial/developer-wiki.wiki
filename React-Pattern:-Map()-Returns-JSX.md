In React, it's simple to turn array data into page elements.  Simply map over the elements, returning JSX:

```javascript
    const getDays = () => {
      const days = ["mon", "tue", "wed"]
      return days.map((day) => {
        return (<div>{day}</div>)
      })
    }
```