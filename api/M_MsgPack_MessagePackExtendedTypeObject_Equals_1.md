# MessagePackExtendedTypeObject.Equals Method (Object)
 

Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a> is equal to this instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override bool Equals(
	Object obj
)
```

**VB**<br />
``` VB
Public Overrides Function Equals ( 
	obj As Object
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackExtendedTypeObject
Dim obj As Object
Dim returnValue As Boolean

returnValue = instance.Equals(obj)
```

**C++**<br />
``` C++
public:
virtual bool Equals(
	Object^ obj
) override
```

**F#**<br />
``` F#
abstract Equals : 
        obj : Object -> bool 
override Equals : 
        obj : Object -> bool 
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a> to compare with this instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a> is equal to this instance; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="Overload_MsgPack_MessagePackExtendedTypeObject_Equals">Equals Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />