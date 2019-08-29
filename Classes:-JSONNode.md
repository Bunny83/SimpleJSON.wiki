[Classes Overview](https://github.com/Bunny83/SimpleJSON/wiki/Classes)
# JSONNode

    public abstract partial class JSONNode

This class is the heart of the whole framework. It's the abstract base class for all the different structures that JSON can represent. Most of the time it's recommended to just use JSONNode for almost everything. It provides several abstract / virtual properties to simplify the work with json data.

## Properties
### Data Access
 - public virtual JSONNode [this[int aIndex] { get; set; }](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.this%5Bint-aIndex%5D)
 - public virtual JSONNode [this[string aKey] { get; set; }](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.this%5Bstring-aKey%5D)
 - public virtual int [Count { get; }](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.Count)
 - public virtual string [Value { get; set; }](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.Value)
 - public virtual double AsDouble { get; set; }
 - public virtual int AsInt { get; set; }
 - public virtual float AsFloat { get; set; }
 - public virtual long AsLong { get; set; }
 - public virtual bool AsBool { get; set; }
 - public virtual [JSONArray](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONArray) AsArray { get; }
 - public virtual [JSONObject](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONObject) AsObject { get; }
### Type Checking
 - public abstract [JSONNodeType](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNodeType) Tag { get; }
 - public virtual bool IsNumber { get; }
 - public virtual bool IsString { get; }
 - public virtual bool IsBoolean { get; }
 - public virtual bool IsNull { get; }
 - public virtual bool IsArray { get; }
 - public virtual bool IsObject { get; }
### Enumerables
 - public virtual IEnumerable<JSONNode> Children { get; }
 - public IEnumerable<JSONNode> DeepChildren { get; }
 - public IEnumerable<KeyValuePair<string, JSONNode>> Linq { get; }
 - public [KeyEnumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.KeyEnumerator) Keys { get; }
 - public [ValueEnumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.ValueEnumerator) Values { get; }
### Miscellaneous
 - public virtual bool Inline { get; set; }
## Static Fields
 - public static bool forceASCII;
 - public static bool longAsString;
 - public static bool allowLineComments;

## Methods
 - public virtual void Add(string aKey, JSONNode aItem)
 - public virtual void Add(JSONNode aItem)
 - public virtual JSONNode Remove(string aKey)
 - public virtual JSONNode Remove(int aIndex)
 - public virtual JSONNode Remove(JSONNode aNode)
 - public virtual bool HasKey(string aKey)
 - public virtual JSONNode GetValueOrDefault(string aKey, JSONNode aDefault)
 - public override string ToString()
 - public virtual string ToString(int aIndent)
 - public abstract [JSONNode.Enumerator](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode.Enumerator) GetEnumerator()
 - public override bool Equals(object obj)
 - public override int GetHashCode()

## Static Methods
 - public static JSONNode Parse(string aJSON)