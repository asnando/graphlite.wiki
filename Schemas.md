Schemas are object representations for relational databases <b>Tables</b>. It can be defined using the GraphLite <b>defineSchema</b> method.
```javascript
const product = graphlite.defineSchema('product', {
  tableName: 'products',
  properties: {
    productID: 'primaryKey',
    productDescription: 'string',
    productNumber: {
      alias: 'produt_number',
      type: 'number'
    },
    isRelease: 'boolean'
  }
});

const image = graphlite.defineSchema('image', {
  tableName: 'images',
  properties: {
    imageName: 'primaryKey',
    imageSource: 'string',
  }
});
```

The name for the field that will be showed by the query response will be resolved by the name of the key in the root of properties object.

#### Properties Options
| Name | Type | Description | Acceptable |
| ---- | ---- | ----------- | ---------- |
| type | String | Type of the field value on response | pkey, string, number, bool |
| parser | Function | Function that will receive the response value of this column and returns a new value | - |
| alias | String | The name of the column into database that the property refers to | - |
| useLocale | Boolean | If property supports [multi lang](#locales) feature | -
| htm | Boolean | If [Hightlight text match](#htm) feature must be used for this field | -
| raw | String | Raw query containing $1 markups where the real column name will be replaced in. Prefers this query definition when rendering the field name inside the select area json object | -
