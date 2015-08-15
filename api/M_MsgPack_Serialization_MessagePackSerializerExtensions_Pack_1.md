# MessagePackSerializerExtensions.Pack Method (IMessagePackSerializer, Stream, Object, PackerCompatibilityOptions)
 

Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static void Pack(
	this IMessagePackSerializer source,
	Stream stream,
	Object objectTree,
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Pack ( 
	source As IMessagePackSerializer,
	stream As Stream,
	objectTree As Object,
	packerCompatibilityOptions As PackerCompatibilityOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim source As IMessagePackSerializer
Dim stream As Stream
Dim objectTree As Object
Dim packerCompatibilityOptions As PackerCompatibilityOptions

source.Pack(stream, objectTree, packerCompatibilityOptions)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void Pack(
	IMessagePackSerializer^ source, 
	Stream^ stream, 
	Object^ objectTree, 
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Pack : 
        source : IMessagePackSerializer * 
        stream : Stream * 
        objectTree : Object * 
        packerCompatibilityOptions : PackerCompatibilityOptions -> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Serialization_IMessagePackSerializer">MsgPack.Serialization.IMessagePackSerializer</a><br /><a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a> object.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />Destination <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</dd><dt>objectTree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />Object to be serialized.</dd><dt>packerCompatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br />A <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a> which specifies compatibility options.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to serialize *objectTree*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializerExtensions_Pack">Pack Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />