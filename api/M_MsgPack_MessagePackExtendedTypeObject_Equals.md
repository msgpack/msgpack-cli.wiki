# MessagePackExtendedTypeObject.Equals Method (MessagePackExtendedTypeObject)
 

Determines whether the specified <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> is equal to this instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Equals(
	MessagePackExtendedTypeObject other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As MessagePackExtendedTypeObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackExtendedTypeObject
Dim other As MessagePackExtendedTypeObject
Dim returnValue As Boolean

returnValue = instance.Equals(other)
```

**C++**<br />
``` C++
public:
virtual bool Equals(
	MessagePackExtendedTypeObject other
) sealed
```

**F#**<br />
``` F#
abstract Equals : 
        other : MessagePackExtendedTypeObject -> bool 
override Equals : 
        other : MessagePackExtendedTypeObject -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_MsgPack_MessagePackExtendedTypeObject">MsgPack.MessagePackExtendedTypeObject</a><br />The <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> to compare with this instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the specified <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> is equal to this instance; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_self">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="Overload_MsgPack_MessagePackExtendedTypeObject_Equals">Equals Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />