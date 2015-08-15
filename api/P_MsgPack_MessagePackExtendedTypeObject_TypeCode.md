# MessagePackExtendedTypeObject.TypeCode Property 
 

Gets a type code of this object.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public byte TypeCode { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TypeCode As Byte
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackExtendedTypeObject
Dim value As Byte

value = instance.TypeCode

```

**C++**<br />
``` C++
public:
property unsigned char TypeCode {
	unsigned char get ();
}
```

**F#**<br />
``` F#
member TypeCode : byte with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a><br />A type code. Note that values over <a href="http://msdn2.microsoft.com/en-us/library/wck8bky4" target="_self">MaxValue</a> are reserved for MsgPack spec itself.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />