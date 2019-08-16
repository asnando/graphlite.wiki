Refers to hightlight text match feature. This feature hightlightes the matching sub strings of the response values from the enabled schema properties within a ```<strong>``` enclose query. Properties that must be hightlighted must contains the ```htm``` property as enabled in the schema definition.

<i>Text hightlight will only be working when you use a query filter with the ```htm``` feature support.</i>

Example:
```javascript
const mySchema = {
  // ...
  someProperty: {
    alias: 'columnName',
    type: 'string',
    htm: true,
  }
};

const myQuery = {
  // ...
  product: {
    mySchema: {
      properties: '*',
      where: {
        text: {
          // ...
          htm: true,
        },
      }
    }
  }
};

// Then when using the query:
graphlite.findAll('myQuery', {
  text: 'productName',
}).then((data) => {
  console.log(data);
  // {
  //   someProperty: 'This is the <strong>productName</strong> description',
  // }
});
```