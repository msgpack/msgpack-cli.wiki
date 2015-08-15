# SerializerGenerator.RootType Property 
 

**Note: This API is now obsolete.**

Gets the type of the root object which will be serialized/deserialized.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use TargetTypes instead.")]
public Type RootType { get; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use TargetTypes instead.")>
Public ReadOnly Property RootType As Type
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
Dim value As Type

value = instance.RootType

```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use TargetTypes instead.")]
property Type^ RootType {
	Type^ get ();
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use TargetTypes instead.")>]
member RootType : Type with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a><br />The first entry of <a href="P_MsgPack_Serialization_SerializerGenerator_TargetTypes">TargetTypes</a>. This value will be `null` when the <a href="P_MsgPack_Serialization_SerializerGenerator_TargetTypes">TargetTypes</a> is empty.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />