### Via JSON, you're able to define your own save parameters. These parameters are usually bundled in a single config but separate configs work too.

Supported types include anything that the Godot ``Variant`` type supports.

On its own, this does nothing. (Apart from adding stuff into the save creation screen).
To further explain it, this config system adds parameters to an API which can be accessed by stuff like parts, planets, or some sort of campaign/mission system **(many of the implementations of this API are yet to be implemented)**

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
          "In this case, the data is an array.",
          "But the data can be any Variant type!"
        ],

       "selector": {
         "arraySelectorType": "optionSingle"
       }

       "dependency": {
          "setting": "otherSetting",
          "item": "TEST1"
       }
    }
  ]
}
```