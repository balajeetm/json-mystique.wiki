The features of **"to"** are as below

* The attribute "to" can either appear in a tarot/rule json or within the turn json object.
* This attribute refers to a single field in the output json that needs to be populated
* The output field is denoted as a fully qualified path, as an array of json strings
  
  For eg.
  `"to": ["author", "name"]` refers to the name fields in the below json
  ```json
  {
    "author": {
      "name": "Bala"
    }
  }
  ```

### Why is the fully qualified path an array of strings?

As per the json [specification](http://www.json.org/), the field name is mandated to a be string. But the string can contain any character, including special characters. It just needs to be a valid string.

In order to fully quantify a path, we could have any delimiter. For eg. if we chose to use "."(dot) in the above example, the name field would be denote as below
`"to": "author.name"`

The looks wonderful. However, if the input json is as below
  ```json
  {
    "author": {
      "name": {
        "first.name": "bala"
      }
    }
  }
  ```

We would refer to the "first name" as below
`"to": "author.first.name"`

The same rule would also denote the "name field" in the below json
```json
{
  "author": {
    "name": {
      "first": {
        "name": "bala"
      }
    }
  }
}
```

Would it be any better if we chose to use a non frequent character like "carot"(^) instead of a frequently used "."(dot)?

**Ofcourse NOT**. We would only be delaying the problem. Since the field name can be any valid string, We decided to use an array of strings to fully quantify a field.

Sounds reasonable. How do we full quantify an item within an array?

### Array Index Notation - "[n]"
The array index notation is used to denote "n"th element inside an array.
If you want pick the "n"th item in an array, 
Similarly, in the **"to"**, the array index notation is used to place the transformed item into the nth item of the array.
JsonMystique, automatically inserts null items into the array until the indexed item.