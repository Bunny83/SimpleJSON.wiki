# Classes

### Base class
 - [JSONNode](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode) This is the base class for all relevant classes

### Collection classes
 - [JSONObject]() This class represents a json object `{ }`
 - [JSONArray]() This class represents a json array `[ ]`

### Data classes
 - [JSONNumber]() This class represents a number value `3.1415`
 - [JSONString]() This class represents a string value `"Hello World!"`
 - [JSONBool]() This class represents a boolean value `true` / `false`
 - [JSONNull]() This class represents a null value `null`

### Internal utility classes
 - [JSONLazyCreator]() This is an internally used class to allow lazy initialization of a json structure
 - [JSON]() This is just an empty class wrapper for `JSONNode.Parse()` so one can simply use `JSON.Parse()`
