# PackerUnpackerExtensions.PackDictionary(*TKey*, *TValue*) Method (Packer, IDictionary(*TKey*, *TValue*))
 

Packs specified dictionary with the default context.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Packer PackDictionary<TKey, TValue>(
	this Packer source,
	IDictionary<TKey, TValue> dictionary
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PackDictionary(Of TKey, TValue) ( 
	source As Packer,
	dictionary As IDictionary(Of TKey, TValue)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim source As Packer
Dim dictionary As IDictionary(Of TKey, TValue)
Dim returnValue As Packer

returnValue = source.PackDictionary(dictionary)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TKey, typename TValue>
static Packer^ PackDictionary(
	Packer^ source, 
	IDictionary<TKey, TValue>^ dictionary
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PackDictionary : 
        source : Packer * 
        dictionary : IDictionary<'TKey, 'TValue> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br />The <a href="T_MsgPack_Packer">Packer</a>.</dd><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />The dictionary to be serialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of keys of the dictionary.</dd><dt>TValue</dt><dd>The type of values of the dictionary.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />*source*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_MsgPack_Packer">Packer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot serialize *dictionary*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions Class</a><br /><a href="Overload_MsgPack_PackerUnpackerExtensions_PackDictionary">PackDictionary Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />