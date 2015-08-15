# MessagePackExtendedTypeObject Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> struct.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackExtendedTypeObject(
	byte typeCode,
	byte[] body
)
```

**VB**<br />
``` VB
Public Sub New ( 
	typeCode As Byte,
	body As Byte()
)
```

**VB Usage**<br />
``` VB Usage
Dim typeCode As Byte
Dim body As Byte()

Dim instance As New MessagePackExtendedTypeObject(typeCode, 
	body)
```

**C++**<br />
``` C++
public:
MessagePackExtendedTypeObject(
	unsigned char typeCode, 
	array<unsigned char>^ body
)
```

**F#**<br />
``` F#
new : 
        typeCode : byte * 
        body : byte[] -> MessagePackExtendedTypeObject
```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />A type code of this extension object.</dd><dt>body</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />A binary value portion.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The *typeCode* is over 127. Higher values are reserved for MessagePack format specification.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>The *body* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />