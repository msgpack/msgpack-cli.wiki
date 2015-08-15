# SerializerGenerator.TargetTypes Property 
 

**Note: This API is now obsolete.**

Gets target types will be generated dedicated serializers.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static methods instead.")]
public ICollection<Type> TargetTypes { get; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static methods instead.")>
Public ReadOnly Property TargetTypes As ICollection(Of Type)
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
Dim value As ICollection(Of Type)

value = instance.TargetTypes

```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static methods instead.")]
property ICollection<Type^>^ TargetTypes {
	ICollection<Type^>^ get ();
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static methods instead.")>]
member TargetTypes : ICollection<Type> with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>)<br />A collection which stores target types will be generated dedicated serializers.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />