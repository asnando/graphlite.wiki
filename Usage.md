## Usage
```javascript
const Graphlite = require('graphlite');

// ... schemas, queries, associations, connection, locales
const graphliteInstance = new Graphlite({
  /* ...options */
});

graphliteInstance
  .findAll(queryName, queryOptions)
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

#### Constructor options
| Key | Type | Required |
| --- | ---- | -------- |
| schemas | Array of [schemas](#schemas) | true |
| queries | Array of [queries](#queries) | true |
| associations | Function([associations](#associations)) | false |
| connection | Function([connection](#connection-provider)) | true |
| locales | Object([locales](#locales)) | false |
| debug | Boolean | false |