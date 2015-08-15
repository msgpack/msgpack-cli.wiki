# MessagePackObjectEqualityComparer.GetHashCode Method 
 

Returns a hash code for the specified <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public int GetHashCode(
	MessagePackObject obj
)
```

**VB**<br />
``` VB
Public Function GetHashCode ( 
	obj As MessagePackObject
) As Integer
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectEqualityComparer
Dim obj As MessagePackObject
Dim returnValue As Integer

returnValue = instance.GetHashCode(obj)
```

**C++**<br />
``` C++
public:
virtual int GetHashCode(
	MessagePackObject obj
) sealed
```

**F#**<br />
``` F#
abstract GetHashCode : 
        obj : MessagePackObject -> int 
override GetHashCode : 
        obj : MessagePackObject -> int 
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />A hash code for *obj*, suitable for use in hashing algorithms and data structures like a hash table.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132155" target="_self">IEqualityComparer(T).GetHashCode(T)</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectEqualityComparer">MessagePackObjectEqualityComparer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />