# Classes

### Base class
 - [JSONNode](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode) This is the base class for all relevant classes
   - [JSONNode.Enumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.Enumerator) This is a struct enumerator that can handle both JSONArrays and JSONObjects.
   - [JSONNode.ValueEnumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.ValueEnumerator) Another struct enumerator that only iterates through the values of the JSONNode.Enumerator
   - [JSONNode.KeyEnumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.KeyEnumerator) Another struct enumerator that only iterates through the keys of the JSONNode.Enumerator
   - [JSONNode.LinqEnumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.LinqEnumerator) This is an actual class enumerator that wraps the struct Enumerator but actually implements the IEnumerator and IEnumerable interfaces so it can be used with Linq.

### Collection classes
 - [JSONObject](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONObject) This class represents a json object `{ }`
 - [JSONArray](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONArray) This class represents a json array `[ ]`

### Data classes
 - [JSONNumber](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNumber) This class represents a number value `3.1415`
 - [JSONString](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONString) This class represents a string value `"Hello World!"`
 - [JSONBool](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONBool) This class represents a boolean value `true` / `false`
 - [JSONNull](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNull) This class represents a null value `null`

### Internal / utility classes and types
 - [JSONLazyCreator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONLazyCreator) This is an internally used class to allow lazy initialization of a json structure
 - [JSON](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSON) This is just an empty class wrapper for `JSONNode.Parse()` so one can simply use `JSON.Parse()`
 - [JSONNodeType](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNodeType) This is an enum that describes the JSONNode type
 - [JSONTextMode](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONTextMode) This is an enum that controls the text output (Compact / Indented)

