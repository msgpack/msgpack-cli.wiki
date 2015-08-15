# MessagePackExtendedTypeObject.Unpack Method 
 

Creates a new instance of the <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> struct.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackExtendedTypeObject Unpack(
	byte typeCode,
	byte[] body
)
```

**VB**<br />
``` VB
Public Shared Function Unpack ( 
	typeCode As Byte,
	body As Byte()
) As MessagePackExtendedTypeObject
```

**VB Usage**<br />
``` VB Usage
Dim typeCode As Byte
Dim body As Byte()
Dim returnValue As MessagePackExtendedTypeObject

returnValue = MessagePackExtendedTypeObject.Unpack(typeCode, 
	body)
```

**C++**<br />
``` C++
public:
static MessagePackExtendedTypeObject Unpack(
	unsigned char typeCode, 
	array<unsigned char>^ body
)
```

**F#**<br />
``` F#
static member Unpack : 
        typeCode : byte * 
        body : byte[] -> MessagePackExtendedTypeObject 

```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />A type code of this extension object.</dd><dt>body</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />A binary value portion.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a><br />\[Missing <returns> documentation for "M:MsgPack.MessagePackExtendedTypeObject.Unpack(System.Byte,System.Byte[])"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>The *body* is `null`.</td></tr></table>

## Remarks
This method allows reserved type code. It means that this method does not throw exception when the *typeCode* is reserved value (greater then 0x7F).

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />