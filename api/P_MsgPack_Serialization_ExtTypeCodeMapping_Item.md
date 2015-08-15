# ExtTypeCodeMapping.Item Property 
 

Gets a mapped byte to the specified ext type name.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public byte this[
	string name
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	name As String
) As Byte
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
Dim name As String
Dim value As Byte

value = instance(name)

```

**C++**<br />
``` C++
public:
property unsigned char default[String^ name] {
	unsigned char get (String^ name);
}
```

**F#**<br />
``` F#
member Item : byte with get

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the ext type.</dd></dl>

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a><br />\[Missing <value> documentation for "P:MsgPack.Serialization.ExtTypeCodeMapping.Item(System.String)"\]

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a><br />The byte code for specified ext type in the current context.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*name* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*name* is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9a35cy81" target="_self">KeyNotFoundException</a></td><td>*name* is not registered as known ext type name.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />