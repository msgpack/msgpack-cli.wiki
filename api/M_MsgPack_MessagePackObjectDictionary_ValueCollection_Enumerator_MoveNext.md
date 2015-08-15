# MessagePackObjectDictionary.ValueCollection.Enumerator.MoveNext Method 
 

Advances the enumerator to the next element of the underlying collection.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool MoveNext()
```

**VB**<br />
``` VB
Public Function MoveNext As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection.Enumerator
Dim returnValue As Boolean

returnValue = instance.MoveNext()
```

**C++**<br />
``` C++
public:
virtual bool MoveNext() sealed
```

**F#**<br />
``` F#
abstract MoveNext : unit -> bool 
override MoveNext : unit -> bool 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the enumerator was successfully advanced to the next element; `false` if the enumerator has passed the end of the collection.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ycwa4b0c" target="_self">IEnumerator.MoveNext()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>The collection was modified after the enumerator was created.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection_Enumerator">MessagePackObjectDictionary.ValueCollection.Enumerator Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />