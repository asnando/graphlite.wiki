Data can be fetched by using the ```findAll``` or ```findOne``` methods from the Graplite instance.
These methods can receive two argument objects. The first object represents the filters that will be used by the query within its values, while the second object receive some extra options for pagination, ordering, etc.

| Option | Type   | Required | Default | Description |
| ------ | ------ | -------- | ------- | ----------- |
| page   | Number | false    | 1       | -
| size   | Number | false    | 100     | -
| orderBy | String/Array | false | - | -
| count | Boolean | false | true | -
| locale | String | false | - | Name of the defined locale to use with the query. If locale does not match it will detect the default one.
| htm | Array[String] | false | - | Query can hightlight specific words on response for properties with ```htm``` feature enabled. You can specify a list of strings that will be hightlighted.

```javascript
graphlite.findAll('product-list', {
  id: 38125,
  page: 1,
  size: 30,
  orderBy: 'productNumber',
}).then(data => {
  console.log(data.rows[0]);
  /* {
    id: 38125,
    productDescription: '...',
    productNumber: 38125,
    isRelease: true,
    imageSource: 'data:image/png;base64,...',
    vehicles: [
      { vehicleDescription: '...' },
      { vehicleDescription: '...' },
      { vehicleDescription: '...' }
    ]
  } */  
});
```

## Response
The response will be an object with the following properties:

| Name | Type | Description |
| ---- | ---- | ----------- |
| rows | Array | Array containing all rows object values fetched from the database |
| total | Number | Count the total number of rows that query have matched from the query |
| count | Number | Count the number of rows loaded by the actual page ```(equals to the rows.length)``` |