JsonLever is an utility packaged with JsonMystique to easily operate on jsons

## Usage Guide

### Step 1
As previously stated, Json Mystique uses spring for dependency injection and wiring.
Json Mystique objects thus should be added to the component scan path so that they can be boot loaded
So if you are using Spring already, add the below Json Mystique config to the class path as below

`@Import(value={JsonMystiqueConfig.class})`

If you are using xml as a spring configuration file, add the below

`<context:component-scan base-package="com.futuresight.util.mystique" />`

### Step 2
Autowire the JsonMystique class into the class where you wish to perform the json transform. This can be done as below

`@Autowired`
`private JsonLever jsonLever;`

Or if your class had access to application context

`JsonLever jsonLever = context.getBean(JsonLever.class);`

## Utilities

### New Json Array

syntax : `public JsonArray newJsonArray(JsonElement... path)`

Utility method to create a new json array with json elements.
You can pass any number of JsonElements

eg.

`JsonArray array = jsonLever.newJsonArray(new JsonPrimitive("str1"), new JsonPrimitive("str2"))`

### Get Field within a JsonElement

syntax : `public JsonElement getField(JsonElement source, JsonArray path)`

* Used to retrieve a field from a jsonelement.
* The path is a jsonArray that defines the fully qualified path to the field
* The JsonElement can either be an object, array, or primitive (string, boolean, number)

#### JsonObject

During the roadtrip example, we planned to copy few movie dvds so that we can watch them in the tents at the trip. We had many movies of different genres. Their genres were identified by a genre rating on the DVD. We wanted to mark the DVD with the explicit genre when we put it in the backpack. The genre name and genre ratings were however available in a catalog in the wardrobe.

**inputJson**
```json
{
  "wardrobe": {
    "videoGenreCatalog": [
      {
        "genreCode": "act",
        "descr": "Action"
      },
      {
        "genreCode": "com",
        "descr": "Comedy"
      },
      {
        "genreCode": "adu",
        "descr": "Adult"
      }
    ],
    "dvd": {
      "name": "Rambo",
      "genre": "act"
    }
  }
}
```

Now if we want to pick the movie name for the DVD, do the below

`JsonElement name = jsonLever.getField(source, jsonLever.newJsonArray("dvd", "name"));`




