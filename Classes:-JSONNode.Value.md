[back](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode)

`public virtual string Value { get; set; }`

This property will convert a JSONNode that represents a json primitive value as string. So if you read this property and the node is a

 - JSONString, it will simply return the string it represents.
 - JSONNumber, it will use `double.ToString(CultureInfo.InvariantCulture)` to convert the number value into a string.
 - JSONBool, it will return [bool.ToString()](https://docs.microsoft.com/en-us/dotnet/api/system.boolean.tostring?view=netframework-4.8)
 - JSONNull, it will return `"null"`
 - All other classes will simply return an empty string `""`

Writing this property will do the reverse and try to convert the string to the actual underlying type. If the node is a

 - JSONString the internal string will simply be set to the given value.
 - JSONNumber it will use `double.TryParse()` with the invariant culture. If the parsing fails the value will stay unchanged. If the parsing succeeds the value will be changed accordingly.
 - JSONBool [bool.TryParse()](https://docs.microsoft.com/en-us/dotnet/api/system.boolean.tryparse?view=netframework-4.8#System_Boolean_TryParse_System_String_System_Boolean__) will be used
 - JSONNull nothing will happen since this is a special constant which will always represent null.
 - All other classes will ignore the usage of the setter.

## Remarks

If you need a more specific string conversion of a certain value you might want to read the actual type and do the conversion yourself. For example if you have a JSONNumber and want it to display as an integer with 4 leading zeros you can do:

    string num = node.AsInt.ToString("D4");

Note that the Value property will just return the raw data and not json text. If you're looking for how to convert a JSONNode back to json text, see the [ToString()](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.ToString()) methods