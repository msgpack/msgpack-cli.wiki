# MessagePackObjectDictionary.Item Property 
 

Gets or sets the element with the specified key.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject this[
	MessagePackObject key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As MessagePackObject
) As MessagePackObject
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim key As MessagePackObject
Dim value As MessagePackObject

value = instance(key)

instance(key) = value
```

**C++**<br />
``` C++
public:
virtual property MessagePackObject default[MessagePackObject key] {
	MessagePackObject get (MessagePackObject key) sealed;
	void set (MessagePackObject key, MessagePackObject value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : MessagePackObject with get, set
override Item : MessagePackObject with get, set
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />Key for geting or seting value.</dd></dl>

#### Property Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />The element with the specified key.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/zyxt2e2h" target="_self">IDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*key* is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9a35cy81" target="_self">KeyNotFoundException</a></td><td>The property is retrieved and *key* is not found.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>The property is set and this instance is frozen.</td></tr></table>

## Remarks

Note that tiny integers are considered equal regardless of its CLI <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>, and UTF-8 encoded bytes are considered equals to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>.

This method approaches an O(1) operation.


## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />