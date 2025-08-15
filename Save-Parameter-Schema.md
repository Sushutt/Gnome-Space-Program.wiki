Via JSON, you're able to define your own save parameters. These parameters are usually bundled in a single config but separate configs work too.

Supported types include strings, numbers, booleans, arrays, and dictionaries.

Example of a parameter config:

```json
{
  "configType": "saveParameters",
  "parameters": [
    {
        "name": "exampleParam",
        "selectable": true,
        "resetOnLoad": false,

        "data": "Hello! I am data!"
    }
  ]
}
```