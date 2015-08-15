# ExtTypeCodeMapping.Add Method 
 

Adds the known ext type mapping.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Add(
	string name,
	byte typeCode
)
```

**VB**<br />
``` VB
Public Function Add ( 
	name As String,
	typeCode As Byte
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
Dim name As String
Dim typeCode As Byte
Dim returnValue As Boolean

returnValue = instance.Add(name, typeCode)
```

**C++**<br />
``` C++
public:
bool Add(
	String^ name, 
	unsigned char typeCode
)
```

**F#**<br />
``` F#
member Add : 
        name : string * 
        typeCode : byte -> bool 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the ext type.</dd><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />The ext type code to be mapped.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if *name* AND *typeCode* were not registered and then newly registered; `false`, otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*name* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*name* is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*typeCode* is greater than 0x7F.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />