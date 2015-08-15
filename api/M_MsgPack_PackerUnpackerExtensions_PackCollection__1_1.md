# PackerUnpackerExtensions.PackCollection(*T*) Method (Packer, IEnumerable(*T*), SerializationContext)
 

Packs specified collection with the specified context.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Packer PackCollection<T>(
	this Packer source,
	IEnumerable<T> collection,
	SerializationContext context
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PackCollection(Of T) ( 
	source As Packer,
	collection As IEnumerable(Of T),
	context As SerializationContext
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim source As Packer
Dim collection As IEnumerable(Of T)
Dim context As SerializationContext
Dim returnValue As Packer

returnValue = source.PackCollection(collection, 
	context)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static Packer^ PackCollection(
	Packer^ source, 
	IEnumerable<T>^ collection, 
	SerializationContext^ context
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PackCollection : 
        source : Packer * 
        collection : IEnumerable<'T> * 
        context : SerializationContext -> Packer 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br />The <a href="T_MsgPack_Packer">Packer</a>.</dd><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(*T*)<br />The collection to be serialized.</dd><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />The <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> holds shared serializers.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of items of the collection.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />*source*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Packer">Packer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *context* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot serialize *collection*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions Class</a><br /><a href="Overload_MsgPack_PackerUnpackerExtensions_PackCollection">PackCollection Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />