# SerializerCodeGenerationResult.SerializerTypeNamespace Property 
 

Gets the namespace of the generated serializer.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string SerializerTypeNamespace { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SerializerTypeNamespace As String
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationResult
Dim value As String

value = instance.SerializerTypeNamespace

```

**C++**<br />
``` C++
public:
property String^ SerializerTypeNamespace {
	String^ get ();
}
```

**F#**<br />
``` F#
member SerializerTypeNamespace : string with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The namespace of the generated serializer. This value will not be `null`, but might be empty which represents global namespace.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />