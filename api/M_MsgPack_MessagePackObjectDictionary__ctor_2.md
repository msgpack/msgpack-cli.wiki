# MessagePackObjectDictionary Constructor (Int32)
 

Initializes an empty new instance of the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> class with specified initial capacity.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary(
	int initialCapacity
)
```

**VB**<br />
``` VB
Public Sub New ( 
	initialCapacity As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim initialCapacity As Integer

Dim instance As New MessagePackObjectDictionary(initialCapacity)
```

**C++**<br />
``` C++
public:
MessagePackObjectDictionary(
	int initialCapacity
)
```

**F#**<br />
``` F#
new : 
        initialCapacity : int -> MessagePackObjectDictionary
```


#### Parameters
&nbsp;<dl><dt>initialCapacity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The initial capacity.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*initialCapacity* is negative.</td></tr></table>

## Remarks
This operation is an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="Overload_MsgPack_MessagePackObjectDictionary__ctor">MessagePackObjectDictionary Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />