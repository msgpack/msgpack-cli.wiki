# PackerUnpackerExtensions.Pack(*T*) Method (Packer, IEnumerable(*T*))
 

Packs specified collection with the default context.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Packer Pack<T>(
	this Packer source,
	IEnumerable<T> items
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Pack(Of T) ( 
	source As Packer,
	items As IEnumerable(Of T)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim source As Packer
Dim items As IEnumerable(Of T)
Dim returnValue As Packer

returnValue = source.Pack(items)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static Packer^ Pack(
	Packer^ source, 
	IEnumerable<T>^ items
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Pack : 
        source : Packer * 
        items : IEnumerable<'T> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br />The <a href="T_MsgPack_Packer">Packer</a>.</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(*T*)<br />The collection to be serialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />*source*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Packer">Packer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot serialize the item of *items*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions Class</a><br /><a href="Overload_MsgPack_PackerUnpackerExtensions_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />