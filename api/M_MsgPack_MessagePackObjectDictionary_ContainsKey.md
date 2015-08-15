# MessagePackObjectDictionary.ContainsKey Method 
 

Determines whether the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> contains an element with the specified key.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool ContainsKey(
	MessagePackObject key
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	key As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim key As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.ContainsKey(key)
```

**C++**<br />
``` C++
public:
virtual bool ContainsKey(
	MessagePackObject key
) sealed
```

**F#**<br />
``` F#
abstract ContainsKey : 
        key : MessagePackObject -> bool 
override ContainsKey : 
        key : MessagePackObject -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The key to locate in the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> contains an element with the key; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/htszx2dy" target="_self">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*key* is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.</td></tr></table>

## Remarks
This method approaches an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />