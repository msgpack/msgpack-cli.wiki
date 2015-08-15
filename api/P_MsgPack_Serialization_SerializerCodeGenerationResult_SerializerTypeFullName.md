# SerializerCodeGenerationResult.SerializerTypeFullName Property 
 

Gets the full name of the generated serializer type.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string SerializerTypeFullName { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SerializerTypeFullName As String
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationResult
Dim value As String

value = instance.SerializerTypeFullName

```

**C++**<br />
``` C++
public:
property String^ SerializerTypeFullName {
	String^ get ();
}
```

**F#**<br />
``` F#
member SerializerTypeFullName : string with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The full name of the generated serializer type. This property will not be `null` nor empty.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />