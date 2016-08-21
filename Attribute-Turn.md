The features of "turn" are as below

* The turn specifies the transformation required to be carried out to turn or transform the input field/fields, before they can be copied to the destination.
* So far, we only looked at simple copy of fields from the input. Sometimes, they need to be transformed. 

  For eg. Two input fields may need to be concatenated. Or a string may need to be transformed to integer or vice versa or some domain logic may need to be applied

  The turn specifies this transformation
* The turn is a json object. The structure of the json object is defined below
* If a turn object is not specified, it is presumed to be a turn of type ["copy"]("TODO")
* The primary responsibility of the turn is to transform the input and produce a transformed object

## The Turn Structure

Turn can contain any number of fields as the need demands. But few fields will exist in every turn. They are as below

* type
 * Is a string that defines the type of the turn and thus practically, the transformation logic that needs to be applied
 * Each variation of this type has been detailed in the [Turns]("TODO") section
 * If the type is not specified, it is assumed to be a turn of type ["copy"]("TODO")

* from
 * As explained before, this is to granularly chose a field from the input json
 * Is a fully qualified path denoted by an array of strings
 * More details can be found [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-From)

* to
 * Though the primarly responsibility of the turn is to produce a transformed object, the turn can also put the object in the prescribed destination. This is done via the "to" attribute that defines the destination
 * Is a fully qualified path denoted by an array of strings
 * More details can be found [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-To)

* optional
 * This field bears the same meaning as the optional in the tarot/rule
 * More details can be found [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-Optional)

* default
 * As already said, not all transformations will return a non null value
 * Sometimes, one would wish to default a value when null value is produced in the transformation
 * This "default" attribute specifies a default
 * This is a json object
 * The structure of default is as below

### The structure of Default

Default is a json object that can contain the below attributes
* value
 * The value attribute can be any any json element - a primitive (string, number, boolean), json object or a json array
 * If the value attribute is specified in the default, the value of the default is promptly copied to the destination if the result of the transformation is a null value

* turn
 * This field is considered only if the value attribute is not specified
 * This is a json object that specifies a turn
 * Thus a turn, can internally call another turn in case a null value is returned

Apart from the above, there can be many other attributes, each attributes defined depends on the type of turn used.
For more details on turn refer [Turn]("TODO")