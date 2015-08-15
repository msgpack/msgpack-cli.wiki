# MessagePackObjectDictionary.Remove Method 
 

Removes the element with the specified key from the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	MessagePackObject key
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	key As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim key As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.Remove(key)
```

**C++**<br />
``` C++
public:
virtual bool Remove(
	MessagePackObject key
) sealed
```

**F#**<br />
``` F#
abstract Remove : 
        key : MessagePackObject -> bool 
override Remove : 
        key : MessagePackObject -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The key of the element to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the element is successfully removed; otherwise, `false`. This method also returns false if *key* was not found in the original <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k8s489f0" target="_self">IDictionary(TKey, TValue).Remove(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*key* is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.</td></tr></table>

## Remarks
This method approaches an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />