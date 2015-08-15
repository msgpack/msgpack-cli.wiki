# MessagePackSerializerExtensions.Unpack Method 
 

Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Object Unpack(
	this IMessagePackSerializer source,
	Stream stream
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Unpack ( 
	source As IMessagePackSerializer,
	stream As Stream
) As Object
```

**VB Usage**<br />
``` VB Usage
Dim source As IMessagePackSerializer
Dim stream As Stream
Dim returnValue As Object

returnValue = source.Unpack(stream)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static Object^ Unpack(
	IMessagePackSerializer^ source, 
	Stream^ stream
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Unpack : 
        source : IMessagePackSerializer * 
        stream : Stream -> Object 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Serialization_IMessagePackSerializer">MsgPack.Serialization.IMessagePackSerializer</a><br /><a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a> object.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />Source <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a><br />Deserialized object.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize from *stream*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />