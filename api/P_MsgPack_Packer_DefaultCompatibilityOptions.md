# Packer.DefaultCompatibilityOptions Property 
 

Gets or sets the default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a> for all instances.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static PackerCompatibilityOptions DefaultCompatibilityOptions { get; set; }
```

**VB**<br />
``` VB
Public Shared Property DefaultCompatibilityOptions As PackerCompatibilityOptions
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim value As PackerCompatibilityOptions

value = Packer.DefaultCompatibilityOptions

Packer.DefaultCompatibilityOptions = value
```

**C++**<br />
``` C++
public:
static property PackerCompatibilityOptions DefaultCompatibilityOptions {
	PackerCompatibilityOptions get ();
	void set (PackerCompatibilityOptions value);
}
```

**F#**<br />
``` F#
static member DefaultCompatibilityOptions : PackerCompatibilityOptions with get, set

```


#### Property Value
Type: <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a><br />The default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>. The default value is <a href="T_MsgPack_PackerCompatibilityOptions">Classic</a>.

## Remarks

Note that modification of this value will affect all new instances from the point. Existent instances are not afectted by the modification.

This property is intended to be set in application initialization code.

Note that the default value is <a href="T_MsgPack_PackerCompatibilityOptions">Classic</a>, not <a href="T_MsgPack_PackerCompatibilityOptions">None</a>.


## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />