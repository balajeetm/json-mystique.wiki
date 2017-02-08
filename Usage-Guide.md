# Usage Guide

## Configuring Json Mystique
Below are the steps to configure json mystique to get it booted up using native library or the starter.

Although you could just copy Json Mystique jars, we generally recommend that you use a build tool that supports dependency management (such as Maven or Gradle).

### Json Mystique - Native Library
---

#### Step 1
Add the json-mystique jar to your classpath.
If you are using maven for dependency management, add the below json-mystique dependency to your pom file

```xml
<dependency>
  <groupId>com.balajeetm.mystique</groupId>
  <artifactId>json-mystique</artifactId>
  <version>2.x.x</version>
</dependency>
```

#### Step 2
As previously stated, Json Mystique uses spring for dependency injection and wiring.
If you are using the native library, Json Mystique beans should be manually added to the component scan path so that they can be boot loaded
So if you are using Spring already, add the below Json Mystique config to the Spring Configuration as below

`@Import(value={JsonMystiqueConfig.class})`

===

### Spring Web, Spring Boot and Gson
---
Json Mystique uses [Gson](https://github.com/google/gson) for all json serialisation or deserialisation.
If you familiar with [spring-web](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/spring-web.html), spring by default uses Jackson for the same.

So there are cases when both gson and jackson are in your classpath, especially in spring web applications 
This isn't particularly a problem. The only catch however is, Jackson cannot deserialise/serialise gson objects.
What this means is that, if any of your [RestControllers](https://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc-ann-restcontroller) is returning Gson Json Objects, you would get a marshalling error from spring.

To work around the problem, 
spring suggests you to use Gson as the default serialiser/deserialiser for json objects instead.
This works like charm.

However, if you are using [SpringBoot's](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/) [Actuator](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready), using Gson as the default serialiser would mess up the response.
This is because actuator heavily depends on Jackson for serialisation/deserialisation by using Jackson's annotations.

This is a sticky problem.
Json-Mystique provides a solution out of the box for such issues. It can automatically configure the [Jackson](https://github.com/FasterXML/jackson), to serialise/deserialise Gson Json Objects. To do so, add the below Json Mystique config to the Spring Configuration as below

`@Import(value={MystiqueMvcConfig.class})`

===

### Json Mystique - Spring Boot Starter
---

Starters are a set of convenient dependency descriptors that you can include in your application. You get a one-stop-shop for all the Json Mystique configurations via the json mystique starter

#### Step 1
If you are using maven for dependency management, add the below json-mystique-starter dependency to your pom file

```xml
<dependency>
  <groupId>com.balajeetm.mystique</groupId>
  <artifactId>json-mystique-starter</artifactId>
  <version>2.x.x</version>
</dependency>
```

That's it, you are good to go!
All beans are autoconfigured.
Even Jackson is autoconfigured to serialise/deserialise Gson Json Objects automatically, iff, Jackson is found to be available in the classpath 

## Using Json Mystique
Once json mystique is appropriately configured and all beans are available, json mystique can be used as below for Json transformation

#### Step 1
Autowire the JsonMystique class into the class where you wish to perform the json transform. This can be done as below

`@Autowired`
`private JsonMystique jsonMystique;`

Or if your class had access to application context

`JsonMystique jsonMystique = context.getBean(JsonMystique.class);`

#### Step 2
Next, the rule set files for Json Transformation have to be added to the classpath.
JsonMystique looks for the ruleset files with the extension **".mys"** in the classpath under a folder called **"jsonmystique"**. These files can also be found in sub-folders under "jsonmystique" folder. So if you want to group your mystique tarot files based on your domain, feel free to do so

If you are using maven for build management, add a folder called **"jsonmystique"** to your **"src/main/resources"** and put all your ruleset files in this folder.

> Remember, the extension of these files has to be **".mys"**

#### Step 3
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

====

## The Rule Set File
The rule set file is a json that specifies a list of transformations for the various fields of the input json.
These transformations are called rules/tarots.
Let's take up an example and build the rule set file incrementally.

### Time for a road trip 
So, we are getting ready for a road trip and we are trying to gather items for the road trip.
The input json denotes the items that exists in the house at various places and the output json specifies where these items need to be for the road trip.

Cool, now that the stage is set. Let's begin

For starters, let's understand a simple usage of mystique and then later go deeper down the rabbit hole.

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

## The RuleSet/Tarot Structure

So far, we saw a simple example where the values from input json were blindly copied to the output.
Though this is the primary usecase, there are cases wherein we want to transform the input differently.
This transformation of one or more input fields to an output field is called a **turn**.
Ruleset file as we know, is an array of rules/tarots. So far, we only saw the "from" and "to" fields of the tarot. There are other attributes that you can use to get more granular control on the turn. Let's go through them

* [**to**](https://github.com/balajeetm/json-mystique/wiki/Attribute-To) 
  * A fully qualified path that denotes the field in the output json that needs to be populated
  * Will refer to only one field in the output json
  * Is an array of strings
  * Items in an array are denoted by the [array index notation](https://github.com/balajeetm/json-mystique/wiki/Attribute-To#array-index-notation---n)
  * eg `"to": ["backpack", "shirt", "[0]"]`

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-To) for more details on **to**

* [**from**](https://github.com/balajeetm/json-mystique/wiki/Attribute-From)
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

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-From) for more details on **from**

* [**turn**](https://github.com/balajeetm/json-mystique/wiki/Attribute-Turn) 
  * Denotes the rule/tarot to apply and thereby transform the input field/fields to output
  * Is a json object, with attributes defining the type of turn and other specifications defining the tarot for the transformation
  * In most cases, the json structure of a turn is similar to that of a tarot "rule" with additional fields specific to the type of transformation applied

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-Turn) for more details on **turn**

* [**optional**](https://github.com/balajeetm/json-mystique/wiki/Attribute-Optional) 
  * Not all transformations will return a non null value
  * Denotes if a transformed null value, should be copied to the output
  * Is a boolean, defaulted to false
  * If optional is true and the transformed value is null, the value is not copied to the output

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-Optional) for more details on **optional**

* [**deps**](https://github.com/balajeetm/json-mystique/wiki/Attribute-Deps) 
  * Some transformations require external/domain dependencies
  * Some dependencies are available in the input json and can thus be processed before starting the transformation
  * The attribute denotes the dependencies that may be required during transformation
  * Is a Json Array
  * The json structure of the object within the array is exactly the same as the turn. Basically, we can define a list of turns to populate the dependencies
  * Is available globally throughtout the transformation session

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-Deps) for more details on **deps**

* [**aces**](https://github.com/balajeetm/json-mystique/wiki/Attribute-Aces) 
  * Sometimes, we may need to preprocess part of the input source before executing the transform
  * Is a json object
  * The json object contains a number of fields, where each field is a [**turn**](https://github.com/balajeetm/json-mystique/wiki/Attribute-Turn)
  * Json Mystique parses the ace and executes these turns and updates the ace object with the output of the turn
  * This transformed output can now be used to during the execution of the tarot

Click [here](https://github.com/balajeetm/json-mystique/wiki/Attribute-Aces) for more details on **aces**

Let's try to understand **[Turns](https://github.com/balajeetm/json-mystique/wiki/The-Turns)** further.
