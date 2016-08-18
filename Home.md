Welcome to the json-mystique wiki!

# Json Mystique
Json mystique is json transformation library written in and for Java. The library takes an input json as a string or jsonElement and transforms the same to a json string or JsonElement.
The transformation is performed via a ruleSet file that specifies the mappings in a json format

## Features and Primary Use Cases
* The library is useful for transforming from one json to another when the input and output jsons are non identical
* Multiple fields from the input can be operated on to map to a single field in the output
* Custom convertors can be easily plugged to handle custom domain logic

## Dependencies
* The library uses maven as its build management
* The library primarily depends on 
    * Spring-Context for Spring based wiring and 
    * Gson for json String to Java pojo transformations

The actual versions can be found in the pom file

## Usage Guide

### Step 1
As previously stated, Json Mystique uses spring for dependency injection and wiring.
Json Mystique objects thus should be added to the component scan path so that they can be boot loaded
So if you are using Spring already, add the below Json Mystique config to the class path as below

`@Import(value={JsonMystiqueConfig.class})`

### Step 2
Autowire the JsonMystique class into the class where you wish to perform the json transform. This can be done as below

`@Autowired`
`private JsonMystique jsonMystique;`

Or if your class had access to application context

`JsonMystique jsonMystique = context.getBean(JsonMystique.class);`

### Step 3
Next, the rule set files for Json Transformation have to be added to the classpath.
JsonMystique looks for the ruleset files with the extension **".mys"** in the classpath under a folder called **"jsonmystique"**

If you are using maven for build management, add a folder called **"jsonmystique"** to you **"src/main/resources"** and put all your ruleset files in this folder.

> Remember, the extension of these files has to be **".mys"**

### Step 4
Now you are all set to use JsonMystique.

There are 8 methods on JsonMystique that can be used for Json transformation

The first 4 methods called *"transform"* which return a GSON POJO version of the json aka JsonElement

* `JsonElement transform(String inputJson, String ruleSetFile)`
  
  Given an inputJson, invoke the above to transform the input json based on your ruleset.
  
  It returns GSON POJO version of the json aka JsonElement
  
  eg `JsonElement transform = jsonMystique.transform(inputJsonString, "myruleset");`

  Where **inputJsonString** refers to the input json in java string format and
  **myruleset** refers to the ruleset file by name **"myruleset.mys"** in the classpath

  > Observe, you do not need to provide the extension **".mys"** when referring to the ruleset file. Just the name would suffice.

* `JsonElement transform(String inputJson, String ruleSetFile, JsonObject deps)`

  You can pass some external dependencies/domain dependencies in the form of a JsonObject

* `JsonElement transform(JsonElement sourceJson, String ruleSetFile)`

  Alternatively, you can pass the input json as a Gson POJO

* `JsonElement transform(JsonElement sourceJson, String ruleSetFile, JsonObject deps)`

  And also pass few domain dependencies as a JsonObject

On the same lines, you can invoke the **transformToString** method to get the transformed json as a java string as below

`String transform = jsonMystique.transformToString(string, "myruleset");`

The overloaded methods from getting a string json are as below :

* `String transformToString(String inputJson, String specName)`
* `String transformToString(JsonElement source, String specName)`
* `String transformToString(String inputJson, String specName, JsonObject deps)`
* `String transformToString(JsonElement source, String specName, JsonObject deps)`

## The Rule Set File
The rule set file is a json that specifies a list of transformations for the various fields of the input json.
Let's take up an example and build the rule set file incrementally.

### Time for a road trip 
So, we are getting ready for a road trip and we are trying to gather items for the road trip.
The input json denotes the items that exists in the house at various places and the output json specifies where these items need to be for the road trip.

Cool, now that the stage is set. Let's begin

### Simple copy of fields
The input json defines my wardrobe which has a shirt, pant and a towel. I want to put them into my backpack defined by the output json

**inputJson**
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

**outputJson**
```json
{
  "backpack": {
    "shirt": {
      "color": "red",
      "size": "40"
    },
    "trouser": {
      "color": "blue",
      "length": "39"
    },
    "handtowel": {
      "color": "white"
    }
  }
}
```

> Observe that the items are moved into backpack and pant is renamed to trouser, with its size renamed to length and towel to handtowel

The ruleset file for the above is
**Ruleset**
```json
[{
	"from": ["wardrobe", "shirt", "color"],
	"to": ["backpack", "shirt", "color"]
}, {
	"from": ["wardrobe", "shirt", "size"],
	"to": ["backpack", "shirt", "size"]
}, {
	"from": ["wardrobe", "pant", "color"],
	"to": ["backpack", "trouser", "color"]
}, {
	"from": ["wardrobe", "pant", "size"],
	"to": ["backpack", "trouser", "length"]
}, {
	"from": ["wardrobe", "towel", "color"],
	"to": ["backpack", "handtowel", "color"]
}]
```

So we see the ruleset is a simple array of transformations, specifying where to pick the field **"from"** and where to paste the corresponding field **"to"**. In this case, we have done nothing but a mere copy of fields, so, no other metadata is needed

Observe here, that unlike the fields of pant and towel, the fields of shirt are copied as is, so instead of copying every field from shirt, we can copy the entire shirt json itself.

After all, **json mystique, let's you transform/copy any json field, be it primitive (string, number, boolean) or complex (array/object)**

So, let's transform the ruleset as below
```json
[{
	"from": ["wardrobe", "shirt"],
	"to": ["backpack", "shirt"]
}, {
	"from": ["wardrobe", "pant", "color"],
	"to": ["backpack", "trouser", "color"]
}, {
	"from": ["wardrobe", "pant", "size"],
	"to": ["backpack", "trouser", "length"]
}, {
	"from": ["wardrobe", "towel", "color"],
	"to": ["backpack", "handtowel", "color"]
}] 
```

> The same can be found as **test1** in the JsonMystique [BDD](https://github.com/balajeetm/json-mystique/blob/master/src/test/java/com/futuresight/util/mystique/JsonGenieBDDTest.java) (Behavior Driven Development) Unit test. Please checkout the codebase and run the BDD as a JUNIT test to see for yourself

### Picking fields from arrays

Its highly unlikely to have just one shirt in the wardrobe, let's say there were three shirts and we want to pick the first one for the trip.
Also, there is a pouch to keep the handtowel separately, and we wish to keep the handtowel in the second rack and not the first. So the input and output json is transformed as below

**inputJson**
```json
{
  "wardrobe": {
    "shirt": [
      {
        "color": "red",
        "size": "40"
      },
      {
        "color": "blue",
        "size": "40"
      },
      {
        "color": "orange",
        "size": "42"
      }
    ],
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

**outputJson**
```json
{
  "backpack": {
    "shirt": {
      "color": "red",
      "size": "40"
    },
    "trouser": {
      "color": "blue",
      "length": "39"
    },
    "handtowel": [
      null,
      {
        "color": "white"
      }
    ]
  }
}
```

> Observe how the first item in the handtowel rack of output is null, since we only filled the second item

The ruleset for the above is
```json
[{
	"from": ["wardrobe", "shirt", "[0]"],
	"to": ["backpack", "shirt"]
}, {
	"from": ["wardrobe", "pant", "color"],
	"to": ["backpack", "trouser", "color"]
}, {
	"from": ["wardrobe", "pant", "size"],
	"to": ["backpack", "trouser", "length"]
}, {
	"from": ["wardrobe", "towel", "color"],
	"to": ["backpack", "handtowel", "[1]", "color"]
}]
```
##### Note - Array Index Notation - "[n]"
The array index notation is used to denote "n"th element inside an array.
Similarly, in the **"to"**, the array index notation is used to place the transformed item into the nth item of the array.
JsonMystique, automatically inserts null items into the array until the indexed item.

> The same can be found as **test2** in the JsonMystique [BDD](https://github.com/balajeetm/json-mystique/blob/master/src/test/java/com/futuresight/util/mystique/JsonGenieBDDTest.java) (Behavior Driven Development) Unit test. Please checkout the codebase and run the BDD as a JUNIT test to see for yourself

## The RuleSet Structure

So far, we saw simple examples where the values from input json were always copied to the output.
Though this is the primary usecase, there are cases wherein we want to transform the input differently.
This transformation of one or more input fields to an output field is called a **turn**
Ruleset file as we know, is an array of rules. So far, we only saw the "from" and "to" fields of the rule. Let's see the other attributes of the rule

* **to** 
  * A fully qualified path that denotes the field in the output json that needs to be populated
  * Will refer to only one field in the output json
  * Is an array of strings
  * Items in an array are denoted by the array index notation
  * eg `"to": ["backpack", "shirt", "[0]"]`

* **from**
  * Denotes one or more fields in the input json that needs to be transformed to an output
  * Uses a fully qualified path to denote a field
  * When referring to a single field, is an array of strings.
    For eg `"from": ["wardrobe", "shirt"]`
  * When referring to multiple fields is an array of array of strings
    For eg `
    "from": [
		["personal", "name"],
		["personal", "id"]
	]` 

* **deps** 
  * Denotes the dependencies that may be required during transformation
  * Is a Json Object. Thus each field is uniquely identified by a key String
  * Is available globally throughtout the transformation session
  * We will detail this soon

* **optional** 
  * Denotes if a transformed null value, should be copied to the output
  * Is a boolean, defaulted to false
  * If optional is true and the transformed value is null, the value is not copied to the output

* **turn** 
  * Denotes the rule applied to transform the input field/fields to output
  * In most cases, a json object with the structure similar to the "rule" with additional fields specific to the type of transformation
  * Is an array of json objects, when multiple turns are specified. In such a case, each turn is evaluated in order for the input fields and the value of the first non null value is copied to the output

Let's try to understand **[Turns](https://github.com/balajeetm/json-mystique/wiki/The-Turns)** further.
