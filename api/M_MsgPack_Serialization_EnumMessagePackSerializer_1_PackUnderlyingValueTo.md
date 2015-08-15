# EnumMessagePackSerializer(*TEnum*).PackUnderlyingValueTo Method 
 

Packs enum value as its underlying value.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract void PackUnderlyingValueTo(
	Packer packer,
	TEnum enumValue
)
```

**VB**<br />
``` VB
Protected MustOverride Sub PackUnderlyingValueTo ( 
	packer As Packer,
	enumValue As TEnum
)
```

**VB Usage**<br />
``` VB Usage
Dim packer As Packer
Dim enumValue As TEnum

Me.PackUnderlyingValueTo(packer, 
	enumValue)
```

**C++**<br />
``` C++
protected:
virtual void PackUnderlyingValueTo(
	Packer^ packer, 
	TEnum enumValue
) abstract
```

**F#**<br />
``` F#
abstract PackUnderlyingValueTo : 
        packer : Packer * 
        enumValue : 'TEnum -> unit 

```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br />The packer.</dd><dt>enumValue</dt><dd>Type: <a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">*TEnum*</a><br />The enum value to be packed.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />