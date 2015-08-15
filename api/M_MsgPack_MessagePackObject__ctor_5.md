# MessagePackObject Constructor (Byte[])
 

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] type which wraps <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance with specified manner.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject(
	byte[] value
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As Byte()
)
```

**VB Usage**<br />
``` VB Usage
Dim value As Byte()

Dim instance As New MessagePackObject(value)
```

**C++**<br />
``` C++
public:
MessagePackObject(
	array<unsigned char>^ value
)
```

**F#**<br />
``` F#
new : 
        value : byte[] -> MessagePackObject
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />A bytes array to be wrapped.</dd></dl>

## Remarks
This constructor invokes <a href="M_MsgPack_MessagePackObject__ctor_6">MessagePackObject(Byte[], Boolean)</a> with `false`, that means if you pass tha bytes array which is valid utf-8, resulting object can be <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, and its <a href="P_MsgPack_MessagePackObject_UnderlyingType">UnderlyingType</a> should be <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject__ctor">MessagePackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />