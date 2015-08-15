# PackerUnpackerExtensions.PackObject Method (Packer, Object, SerializationContext)
 

Packs specified value with the specified context.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Packer PackObject(
	this Packer source,
	Object value,
	SerializationContext context
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PackObject ( 
	source As Packer,
	value As Object,
	context As SerializationContext
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim source As Packer
Dim value As Object
Dim context As SerializationContext
Dim returnValue As Packer

returnValue = source.PackObject(value, 
	context)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static Packer^ PackObject(
	Packer^ source, 
	Object^ value, 
	SerializationContext^ context
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PackObject : 
        source : Packer * 
        value : Object * 
        context : SerializationContext -> Packer 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br />The <a href="T_MsgPack_Packer">Packer</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />The value to be serialized.</dd><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />The <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> holds shared serializers.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />*source*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Packer">Packer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *context* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot serialize *value*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions Class</a><br /><a href="Overload_MsgPack_PackerUnpackerExtensions_PackObject">PackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />