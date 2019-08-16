Queries can have associations between schemas. All associations must be defined in the query definition as a particular case for that query.
Schemas can be associated by one or N relations. GraphLite have four methods for schema association:

| Method |
| ------ |
| hasOne |
| hasMany |
| belongsTo |
| belongsToMany |

<i>* Relations with "N" size will be rendered as array in the query response. Otherwise they will be patched within the parent schema object.</i>

All the association methods above accepts some extra options needed for that associations. The options must be an object containing some of the following keys:

| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| foreignTable | String | Name of the foreign table | - |
| foreignKey | String | Name of the foreign key | - |
| join | String | The type of join used to associate the tables ```(e.g: left/inner)``` | inner |
| using | [String] | When schemas are not directly asssociated but they need to have data patched. ```using``` must receive the name of all the others schemas which goes down the associations tree to turn it into a valid association. | - |
| useSourceKey | String | When the keys used by the association between the tables must be different from it primary keys. The source will repesent the table which ```have``` data from the other table. | - |
| useTargetKey | String | When the keys used by the association between the tables must be different from it primary keys. The target will repesent the table which ```belongs``` to the other table. | - |

#### Using association on query
Here is an example on how to use defined association between two or more schemas within the query:

```javascript
const product = graphlite.defineSchema(/* ... */);
const image = graphlite.defineSchema(/* ... */);

product.hasOne(image, {
  useSourceKey: 'productImageName'
});

image.belongsToOne(product, {
  useTargetKey: 'productImageName'
});
```

#### Using the ```associations``` function directly on the constructor
Graphlite accepts the constructor ```associations``` object option that is refers to a function where all the defined schemas will be defined inside an object(first argument received by the function) and then you can make all the manual associations.

```javascript
const useAssociations = (schemas = {}) => {
  const { product, group } = schemas;
  product.hasOne(group, { /* ... */ });
};

const graphlite = new Graphlite({
  // …
  associations: useAssociations,
});
```