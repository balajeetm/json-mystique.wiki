## The Turns

Turns lets you transform a set of input fields to output.
Let's look at the different turns available in JsonMystique

### The Basic Structure of a Turn

Every turn is a jsonObject, which will contain the below fields
* **type**
  Defines the type of the turn.

That's right. "type" is the only common field amongst all turns. Based on the type of turn there are additional attributes.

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

### Types of Turns
#### The Default Turn / Copy Turn
The default turn is a copy turn.
* The copy turn, copies fields from input Json to the output
* When multiple fields are defined in the rule, copy turn will put all the chosen fields into a JsonArray and copy the same to the destination field

##### The fields of the copy turn are as below
```json
{
	"from": ["wardrobe"],
	"to": ["suitcase", "shirt"],
	"optional": null / true / false,
	"turn": null / {
		"type": null / "copy",
		"default": null / {
			"value": {
				"color": "red",
				"size": "40"
			}
		},
		"from": null / "shirt",
		"to": null / ["suitcase", "shirt"]
	}
}
```

* When a turn is not specified, the default turn applied is the **"Copy"**.
* This merely copies the input field to the output
* If multiple fields are specified in the input, it puts the input fields to a JsonArray and the array is copied to the output
