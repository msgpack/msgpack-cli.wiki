# SerializationContext Constructor (PackerCompatibilityOptions)
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> class with copy of <a href="M_MsgPack_Serialization_SerializerRepository_GetDefault_1">GetDefault(PackerCompatibilityOptions)</a> for specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public SerializationContext(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**VB**<br />
``` VB
Public Sub New ( 
	packerCompatibilityOptions As PackerCompatibilityOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim packerCompatibilityOptions As PackerCompatibilityOptions

Dim instance As New SerializationContext(packerCompatibilityOptions)
```

**C++**<br />
``` C++
public:
SerializationContext(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**F#**<br />
``` F#
new : 
        packerCompatibilityOptions : PackerCompatibilityOptions -> SerializationContext
```


#### Parameters
&nbsp;<dl><dt>packerCompatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br /><a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a> which will be used on built-in serializers.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationContext__ctor">SerializationContext Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />