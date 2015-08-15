# IPackable.PackToMessage Method 
 

Pack this instance itself using specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
void PackToMessage(
	Packer packer,
	PackingOptions options
)
```

**VB**<br />
``` VB
Sub PackToMessage ( 
	packer As Packer,
	options As PackingOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As IPackable
Dim packer As Packer
Dim options As PackingOptions

instance.PackToMessage(packer, options)
```

**C++**<br />
``` C++
void PackToMessage(
	Packer^ packer, 
	PackingOptions^ options
)
```

**F#**<br />
``` F#
abstract PackToMessage : 
        packer : Packer * 
        options : PackingOptions -> unit 

```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a>.</dd><dt>options</dt><dd>Type: <a href="T_MsgPack_PackingOptions">MsgPack.PackingOptions</a><br />Packing options. This value can be null.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*packer* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_IPackable">IPackable Interface</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />