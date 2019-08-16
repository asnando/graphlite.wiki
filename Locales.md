Graphlite supports translation using dynamic column suffix names. For example, if you have a column of product table as ```description``` and you have another column with the description translated to another language like ```description-es```.

You need to tell to Graphlite that specific schema property use translation using the ```useLocale``` boolean property.

And when requesting data you can pass the ```locale``` query option as the locale key name inside configuration object.

If query options locale does not match any locale configuration or no locale is specified then it will assume the first locale of the configuration object as the default.

```javascript
// locales configuration
const locales = {
  'pt-br': {
    columnSuffix: '-ptBR',
  },
  es: {
    columnSuffix: '-es',
  },
  en: {
    columnSuffix: '-en',
  },
};

// and on the schema definition:
const productSchema = {
  properties: {
    // … properies
    description: {
      useLocale: true,
    }
  }
};

const graphlite = new Graphlite({
  // … another options
  locales,
});

graphlite.findAll(queryName, {
  // …options
  locale: 'en',
}).then(({ rows }) => console.log(rows[0].description));
```