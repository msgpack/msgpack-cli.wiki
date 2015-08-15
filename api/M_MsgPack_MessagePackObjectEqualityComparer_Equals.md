# MessagePackObjectEqualityComparer.Equals Method 
 

Determines whether two objects of type <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> are equal.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Equals(
	MessagePackObject x,
	MessagePackObject y
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	x As MessagePackObject,
	y As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectEqualityComparer
Dim x As MessagePackObject
Dim y As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.Equals(x, y)
```

**C++**<br />
``` C++
public:
virtual bool Equals(
	MessagePackObject x, 
	MessagePackObject y
) sealed
```

**F#**<br />
``` F#
abstract Equals : 
        x : MessagePackObject * 
        y : MessagePackObject -> bool 
override Equals : 
        x : MessagePackObject * 
        y : MessagePackObject -> bool 
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The first object to compare.</dd><dt>y</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The second object to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the specified objects are equal; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132154" target="_self">IEqualityComparer(T).Equals(T, T)</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectEqualityComparer">MessagePackObjectEqualityComparer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />