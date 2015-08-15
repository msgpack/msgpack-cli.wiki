# EnumMessagePackSerializer(*TEnum*).PackToCore Method 
 

Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override sealed void PackToCore(
	Packer packer,
	TEnum objectTree
)
```

**VB**<br />
``` VB
Protected Overrides NotOverridable Sub PackToCore ( 
	packer As Packer,
	objectTree As TEnum
)
```

**VB Usage**<br />
``` VB Usage
Dim packer As Packer
Dim objectTree As TEnum

Me.PackToCore(packer, objectTree)
```

**C++**<br />
``` C++
protected:
virtual void PackToCore(
	Packer^ packer, 
	TEnum objectTree
) override sealed
```

**F#**<br />
``` F#
abstract PackToCore : 
        packer : Packer * 
        objectTree : 'TEnum -> unit 
override PackToCore : 
        packer : Packer * 
        objectTree : 'TEnum -> unit 
```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a> which packs values in *objectTree*. This value will not be `null`.</dd><dt>objectTree</dt><dd>Type: <a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">*TEnum*</a><br />Object to be serialized.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />