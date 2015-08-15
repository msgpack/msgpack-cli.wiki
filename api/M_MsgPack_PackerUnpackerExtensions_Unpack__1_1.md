# PackerUnpackerExtensions.Unpack(*T*) Method (Unpacker, SerializationContext)
 

Unpacks specified type value with the specified context.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static T Unpack<T>(
	this Unpacker source,
	SerializationContext context
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Unpack(Of T) ( 
	source As Unpacker,
	context As SerializationContext
) As T
```

**VB Usage**<br />
``` VB Usage
Dim source As Unpacker
Dim context As SerializationContext
Dim returnValue As T

returnValue = source.Unpack(context)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static T Unpack(
	Unpacker^ source, 
	SerializationContext^ context
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Unpack : 
        source : Unpacker * 
        context : SerializationContext -> 'T 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The <a href="T_MsgPack_Unpacker">Unpacker</a>.</dd><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />The <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> holds shared serializers.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: *T*<br />The deserialized value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Unpacker">Unpacker</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *context* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot deserialize *T* value.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions Class</a><br /><a href="Overload_MsgPack_PackerUnpackerExtensions_Unpack">Unpack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />