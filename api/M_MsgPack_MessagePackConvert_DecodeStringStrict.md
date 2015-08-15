# MessagePackConvert.DecodeStringStrict Method 
 

Decode specified byte[] by default encoding.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static string DecodeStringStrict(
	byte[] value
)
```

**VB**<br />
``` VB
Public Shared Function DecodeStringStrict ( 
	value As Byte()
) As String
```

**VB Usage**<br />
``` VB Usage
Dim value As Byte()
Dim returnValue As String

returnValue = MessagePackConvert.DecodeStringStrict(value)
```

**C++**<br />
``` C++
public:
static String^ DecodeStringStrict(
	array<unsigned char>^ value
)
```

**F#**<br />
``` F#
static member DecodeStringStrict : 
        value : byte[] -> string 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />Byte[] value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />Decoded *value*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*value* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9wtswedd" target="_self">DecoderFallbackException</a></td><td>*value* contains non-UTF-8 bits.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackConvert">MessagePackConvert Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />