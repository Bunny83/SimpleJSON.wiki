[back](https://github.com/Bunny83/SimpleJSON/wiki/Classes:-JSONNode)

`public virtual int Count { get; }`

This property will return the numbers of elements / members in a JSONArray or JSONObject. For any other JSONNode derived classes this property will always return 0.

It's useful when manually iterating over a JSONArray with a for-loop.