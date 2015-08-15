# MessagePackSerializer(*T*) Constructor (PackerCompatibilityOptions)
 

**Note: This API is now obsolete.**

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> class with default context..

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use MessagePackSerializer (SerlaizationContext, PackerCompatibilityOptions) instead.")]
protected MessagePackSerializer(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use MessagePackSerializer (SerlaizationContext, PackerCompatibilityOptions) instead.")>
Protected Sub New ( 
	packerCompatibilityOptions As PackerCompatibilityOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim packerCompatibilityOptions As PackerCompatibilityOptions

Dim instance As New MessagePackSerializer(packerCompatibilityOptions)
```

**C++**<br />
``` C++
protected:
[ObsoleteAttribute(L"Use MessagePackSerializer (SerlaizationContext, PackerCompatibilityOptions) instead.")]
MessagePackSerializer(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use MessagePackSerializer (SerlaizationContext, PackerCompatibilityOptions) instead.")>]
new : 
        packerCompatibilityOptions : PackerCompatibilityOptions -> MessagePackSerializer
```


#### Parameters
&nbsp;<dl><dt>packerCompatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br />The <a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a> for new packer creation.</dd></dl>

## Remarks
This method supports backword compatibility with 0.4.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_1__ctor">MessagePackSerializer(T) Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />