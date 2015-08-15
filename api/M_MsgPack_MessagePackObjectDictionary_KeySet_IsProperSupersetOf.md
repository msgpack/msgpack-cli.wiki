# MessagePackObjectDictionary.KeySet.IsProperSupersetOf Method 
 

Determines whether this set is proper superset of the specified collection.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsProperSupersetOf(
	IEnumerable<MessagePackObject> other
)
```

**VB**<br />
``` VB
Public Function IsProperSupersetOf ( 
	other As IEnumerable(Of MessagePackObject)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.KeySet
Dim other As IEnumerable(Of MessagePackObject)
Dim returnValue As Boolean

returnValue = instance.IsProperSupersetOf(other)
```

**C++**<br />
``` C++
public:
virtual bool IsProperSupersetOf(
	IEnumerable<MessagePackObject>^ other
) sealed
```

**F#**<br />
``` F#
abstract IsProperSupersetOf : 
        other : IEnumerable<MessagePackObject> -> bool 
override IsProperSupersetOf : 
        other : IEnumerable<MessagePackObject> -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The collection to compare to the current set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this set is proper superset of the specified collection; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd411711" target="_self">ISet(T).IsProperSupersetOf(IEnumerable(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*other* is Nothing.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />