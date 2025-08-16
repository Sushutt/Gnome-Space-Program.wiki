Via JSON, you're able to define your own save parameters. These parameters are usually bundled in a single config but separate configs work too.

Supported types include strings, numbers, booleans, arrays, and dictionaries.

Example of a parameter config:

```json
{
  "configType": "saveParameters",
  "parameters": [
    {
       "name": "testData",
       "resetOnLoad": false,

       "category": "TestData/TestCategory",
       "data": [
          "This is data!",
          "In this case, the data is a dictionary.",
          "But the data can be any Variant type!"
        ],

       "selector": {
         "arraySelectorType": "optionSingle"
       }
    }
  ]
}
```