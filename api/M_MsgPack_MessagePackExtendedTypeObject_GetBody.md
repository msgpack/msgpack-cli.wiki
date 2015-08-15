# MessagePackExtendedTypeObject.GetBody Method 
 

Gets a copy of the binary value portion of this object.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public byte[] GetBody()
```

**VB**<br />
``` VB
Public Function GetBody As Byte()
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackExtendedTypeObject
Dim returnValue As Byte()

returnValue = instance.GetBody()
```

**C++**<br />
``` C++
public:
array<unsigned char>^ GetBody()
```

**F#**<br />
``` F#
member GetBody : unit -> byte[] 

```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]<br />A copy of the binary value portion of this object. This value will not be null.

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]<br />\[Missing <returns> documentation for "M:MsgPack.MessagePackExtendedTypeObject.GetBody"\]

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />