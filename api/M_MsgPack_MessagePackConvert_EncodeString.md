# MessagePackConvert.EncodeString Method 
 

Encode specified string by default encoding.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static byte[] EncodeString(
	string value
)
```

**VB**<br />
``` VB
Public Shared Function EncodeString ( 
	value As String
) As Byte()
```

**VB Usage**<br />
``` VB Usage
Dim value As String
Dim returnValue As Byte()

returnValue = MessagePackConvert.EncodeString(value)
```

**C++**<br />
``` C++
public:
static array<unsigned char>^ EncodeString(
	String^ value
)
```

**F#**<br />
``` F#
static member EncodeString : 
        value : string -> byte[] 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />String value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]<br />Encoded *value*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*value* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackConvert">MessagePackConvert Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />