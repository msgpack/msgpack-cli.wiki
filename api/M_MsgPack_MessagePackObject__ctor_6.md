# MessagePackObject Constructor (Byte[], Boolean)
 

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] type which wraps <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance with specified manner.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject(
	byte[] value,
	bool isBinary
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As Byte(),
	isBinary As Boolean
)
```

**VB Usage**<br />
``` VB Usage
Dim value As Byte()
Dim isBinary As Boolean

Dim instance As New MessagePackObject(value, isBinary)
```

**C++**<br />
``` C++
public:
MessagePackObject(
	array<unsigned char>^ value, 
	bool isBinary
)
```

**F#**<br />
``` F#
new : 
        value : byte[] * 
        isBinary : bool -> MessagePackObject
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />A bytes array to be wrapped.</dd><dt>isBinary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />`true` if *value* always should be binary; `false`, otherwise.</dd></dl>

## Remarks
When the *isBinary* is `true`, then resulting object represents binary even if the *value* is valid utf-8 sequence, that is, its <a href="P_MsgPack_MessagePackObject_UnderlyingType">UnderlyingType</a> should be <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]. On the other hand, when contrast, the *isBinary* is `false`, and if the *value* is valid utf-8, then the resulting object can be <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, and its <a href="P_MsgPack_MessagePackObject_UnderlyingType">UnderlyingType</a> should be <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject__ctor">MessagePackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />