# SerializerCodeGenerationResult.TargetType Property 
 

Gets the target type of serializer generation.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Type TargetType { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TargetType As Type
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationResult
Dim value As Type

value = instance.TargetType

```

**C++**<br />
``` C++
public:
property Type^ TargetType {
	Type^ get ();
}
```

**F#**<br />
``` F#
member TargetType : Type with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a><br />The target type of serializer generation. This property will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />