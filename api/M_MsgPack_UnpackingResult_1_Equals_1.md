# UnpackingResult(*T*).Equals Method (Object)
 

Compare two instances are equal.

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
Dim instance As UnpackingResult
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
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br /><a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />If *obj* is <a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> and its value is equal to this instance, then true. Otherwise false.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T) Structure</a><br /><a href="Overload_MsgPack_UnpackingResult_1_Equals">Equals Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />