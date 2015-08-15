# SerializationContext.ExtTypeCodeMapping Property 
 

Gets the current mapping table of ext type code.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public ExtTypeCodeMapping ExtTypeCodeMapping { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ExtTypeCodeMapping As ExtTypeCodeMapping
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim value As ExtTypeCodeMapping

value = instance.ExtTypeCodeMapping

```

**C++**<br />
``` C++
public:
property ExtTypeCodeMapping^ ExtTypeCodeMapping {
	ExtTypeCodeMapping^ get ();
}
```

**F#**<br />
``` F#
member ExtTypeCodeMapping : ExtTypeCodeMapping with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping</a><br />The ExtTypeCodeMapping which maps between known ext type names and ext type codes.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />