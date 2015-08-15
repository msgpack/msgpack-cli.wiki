# MessagePackObjectDictionary.Add Method 
 

Adds the specified key and value to the dictionary.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void Add(
	MessagePackObject key,
	MessagePackObject value
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	key As MessagePackObject,
	value As MessagePackObject
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim key As MessagePackObject
Dim value As MessagePackObject

instance.Add(key, value)
```

**C++**<br />
``` C++
public:
virtual void Add(
	MessagePackObject key, 
	MessagePackObject value
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        key : MessagePackObject * 
        value : MessagePackObject -> unit 
override Add : 
        key : MessagePackObject * 
        value : MessagePackObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The key of the element to add.</dd><dt>value</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The value of the element to add. The value can be `null` for reference types.</dd></dl>

#### Return Value
Type: <br />An element with the same key already does not exist in the dictionary and sucess to add then newly added node; otherwise `null`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/cy7xta5e" target="_self">IDictionary(TKey, TValue).Add(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*key* already exists in this dictionary. Note that tiny integers are considered equal regardless of its CLI <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>, and UTF-8 encoded bytes are considered equals to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*key* is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.</td></tr></table>

## Remarks
If <a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a> is less than the capacity, this method approaches an O(1) operation. If the capacity must be increased to accommodate the new element, this method becomes an O(<em>N</em>) operation, where <em>N</em> is <a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a>.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />