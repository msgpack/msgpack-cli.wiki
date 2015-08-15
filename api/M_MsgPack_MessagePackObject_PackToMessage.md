# MessagePackObject.PackToMessage Method 
 

Pack this instance itself using specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void PackToMessage(
	Packer packer,
	PackingOptions options
)
```

**VB**<br />
``` VB
Public Sub PackToMessage ( 
	packer As Packer,
	options As PackingOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim packer As Packer
Dim options As PackingOptions

instance.PackToMessage(packer, options)
```

**C++**<br />
``` C++
public:
virtual void PackToMessage(
	Packer^ packer, 
	PackingOptions^ options
) sealed
```

**F#**<br />
``` F#
abstract PackToMessage : 
        packer : Packer * 
        options : PackingOptions -> unit 
override PackToMessage : 
        packer : Packer * 
        options : PackingOptions -> unit 
```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a>.</dd><dt>options</dt><dd>Type: <a href="T_MsgPack_PackingOptions">MsgPack.PackingOptions</a><br />Packing options. This value can be null.</dd></dl>

#### Implements
<a href="M_MsgPack_IPackable_PackToMessage">IPackable.PackToMessage(Packer, PackingOptions)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*packer* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />