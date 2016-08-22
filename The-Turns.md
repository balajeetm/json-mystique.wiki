## The Turns

Turns lets you transform a set of input fields to output.
We saw the structure of a [turn](https://github.com/balajeetm/json-mystique/wiki/Attribute-Turn)

Turns eventually determine the transformation logic that needs to be applied on the selected input source fields
There can be different type is these turns. Its no surprise that the type attribute of a turn is determines the type of turn.

Let's look at the different turns available in JsonMystique. For simplicity, we'll refer to the mystique turns as MysTurn
* The [Copy MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Copy)
* The [Concat MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Concat)
* The [Condition MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Condition)
* The [Constant MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Constant)
* The [Date MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Date)
* The [GetFromDeps MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-GetFromDeps)
* The [Mystique MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Mystique)
* The [ArrayToMap MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-ArrayToMap)
* The [StringUtils MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-StringUtils)
* The [Chain MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Chain)
* The [Toggle MystTurn](https://github.com/balajeetm/json-mystique/wiki/MystTurn-Toggle)





### In built Turns

Apart from turn of type "bean" (which is used to implement custom turns)
All the other types have the below attributes in common

* **default**
  This is used specify a default value in case the transform yields a null object

* **from**
  Further filter the input source field, for a granular object.
  For eg. Let's assume the input json is as below
```json
{
	"wardrobe": {
		"shirt": {
			"color": "red",
			"size": "40"
		},
		"pant": {
			"color": "blue",
			"size": "39"
		},
		"towel": {
			"color": "white",
			"size": "15"
		}
	}
}
```
and the from defined is `"from":["wardrobe", "shirt"]`
This will yield the the json
```json
{
  "color": "red",
  "size": "40"
}
```

So if the "from" of the turn is defined as `"from": ["color"]`
It will pick "red"
This is for granular filtering.

##### Note
If multiple fields are specified in the from of "rule". Eg. `"from": "[["wardrobe", "shirt"], ["wardrobe", "pant"]]"`
Specifying a granular "from" in turn, will look for the field inside every field chosen in the by the rule.
That is, keeping the same eg. It will choose values "red" & "blue" respectively

* **to**
  This is used to copy the transformed result to the output directly from the turn, instead of specifying the same from the rule.
