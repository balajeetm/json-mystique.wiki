The features of **from** are as below

* The attribute "from" can either appear in a tarot/rule json or within the turn json object
* The attribute can refer to fields from
 * input json
 * dependencies (created from input json + domain dependencies inserted while invoking transform)
 * aces (preprocessed data)
* The attribute can refer to single or multiple fields from any combination of above said parts
* The referred fields are passed to the turn, in the order in which they are specified
* Each field, similar to "to", are denoted by a fully qualified path which is an [array of strings](https://github.com/balajeetm/json-mystique/wiki/Attribute-To#why-is-the-fully-qualified-path-an-array-of-strings)
* Items in an array are denoted by the [array index notation](https://github.com/balajeetm/json-mystique/wiki/Attribute-To#array-index-notation---n)
* If a particular turn needs to be executed for each item of an input source array field, use the [for each]("TODO") notation

## For Each Notation

The for each notation is used to execute a turn for each item within the input source array field