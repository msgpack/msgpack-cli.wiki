# MessagePackObject.Equals Method (MessagePackObject)
 

Compare two instances are equal.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Equals(
	MessagePackObject other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim other As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.Equals(other)
```

**C++**<br />
``` C++
public:
virtual bool Equals(
	MessagePackObject other
) sealed
```

**F#**<br />
``` F#
abstract Equals : 
        other : MessagePackObject -> bool 
override Equals : 
        other : MessagePackObject -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />Whether value of *other* is equal to this instance or not.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_self">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_Equals">Equals Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />