# MessagePackObjectDictionary.TryGetValue Method 
 

Gets the value associated with the specified key.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	MessagePackObject key,
	out MessagePackObject value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As MessagePackObject,
	<OutAttribute> ByRef value As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim key As MessagePackObject
Dim value As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.TryGetValue(key, 
	value)
```

**C++**<br />
``` C++
public:
virtual bool TryGetValue(
	MessagePackObject key, 
	[OutAttribute] MessagePackObject% value
) sealed
```

**F#**<br />
``` F#
abstract TryGetValue : 
        key : MessagePackObject * 
        value : MessagePackObject byref -> bool 
override TryGetValue : 
        key : MessagePackObject * 
        value : MessagePackObject byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The key whose value to get.</dd><dt>value</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the *value* parameter. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this dictionary contains an element with the specified key; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bb299639" target="_self">IDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*key* is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.</td></tr></table>

## Remarks

Note that tiny integers are considered equal regardless of its CLI <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>, and UTF-8 encoded bytes are considered equals to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>.

This method approaches an O(1) operation.


## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />