You must define the query structure to get data from the database. Query is a representation of schemas and the associations between them in graph format. The graph keys must match the desired schema name. For example, if want to fetch data where product is the root of the graph we could do like so:

```javascript
graphlite.defineQuery('products', {
  product: {
    properties: '*'
  }
});
```

and when resolved we will get the products data in the root node like:

```json
[
  { "description": "Product 1" },
  { "description": "Product 2" }
]
```

The nexted nodes in graph will resolve data from associated schemas. It can create a new node inside the response object in case of array associations (defined in [associations](#associations)) or it can merge all the nested schema properties into the current node. See the examples below:

```javascript
graphlite.defineQuery('products', {
  product: {
    properties: '*',
    group: {
      as: 'groups',
      properties: [
        'groupDescription'
      ]
    }
  }
});
```
and then

```json
[
  {
    "description": "Product 1",
    "groups": [
      { "groupDescription": "Group 1" },
      { "groupDescription": "Group 2" },
    ]
  }
]
```

### Query specific keys options
| Name | Type | Description |
| ---- | ---- | ----------- |
| properties | Array[String] | Filter the properties that must be returned for this node data using the properties names from schema definition.
| as | String | Alias for new response object node key (when using array).
| size | Number | Limits the current node with N records.
| where | Object | Object containing filters (static or dynamic) with the [following](#query-filters) configuration.
| groupBy | String, Array[String] | Property name or list of properties names from the schema to be static used for group by.
| orderBy | String, Array[String] | Property name or list of properties names to use as order by. It will be overrided when query options receives a new orderBy array on query call.