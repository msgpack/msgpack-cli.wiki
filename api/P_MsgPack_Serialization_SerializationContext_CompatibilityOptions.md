# SerializationContext.CompatibilityOptions Property 
 

Gets the compatibility options.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public SerializationCompatibilityOptions CompatibilityOptions { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CompatibilityOptions As SerializationCompatibilityOptions
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim value As SerializationCompatibilityOptions

value = instance.CompatibilityOptions

```

**C++**<br />
``` C++
public:
property SerializationCompatibilityOptions^ CompatibilityOptions {
	SerializationCompatibilityOptions^ get ();
}
```

**F#**<br />
``` F#
member CompatibilityOptions : SerializationCompatibilityOptions with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationCompatibilityOptions">SerializationCompatibilityOptions</a><br />The <a href="T_MsgPack_Serialization_SerializationCompatibilityOptions">SerializationCompatibilityOptions</a> which stores compatibility options. This value will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />