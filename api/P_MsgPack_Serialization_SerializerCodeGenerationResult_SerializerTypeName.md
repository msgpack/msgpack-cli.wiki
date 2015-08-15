# SerializerCodeGenerationResult.SerializerTypeName Property 
 

Gets the type name of the generated serializer.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string SerializerTypeName { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SerializerTypeName As String
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationResult
Dim value As String

value = instance.SerializerTypeName

```

**C++**<br />
``` C++
public:
property String^ SerializerTypeName {
	String^ get ();
}
```

**F#**<br />
``` F#
member SerializerTypeName : string with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The type name of the generated serializer. This property will not be `null` nor empty.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />