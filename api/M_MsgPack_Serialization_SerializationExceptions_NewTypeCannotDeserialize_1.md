# SerializationExceptions.NewTypeCannotDeserialize Method (Type, String, Exception)<strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that value type cannot deserialize.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewTypeCannotDeserialize(
	Type type,
	string memberName,
	Exception inner
)
```

**VB**<br />
``` VB
Public Shared Function NewTypeCannotDeserialize ( 
	type As Type,
	memberName As String,
	inner As Exception
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim type As Type
Dim memberName As String
Dim inner As Exception
Dim returnValue As Exception

returnValue = SerializationExceptions.NewTypeCannotDeserialize(type, 
	memberName, inner)
```

**C++**<br />
``` C++
public:
static Exception^ NewTypeCannotDeserialize(
	Type^ type, 
	String^ memberName, 
	Exception^ inner
)
```

**F#**<br />
``` F#
static member NewTypeCannotDeserialize : 
        type : Type * 
        memberName : string * 
        inner : Exception -> Exception 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The target type.</dd><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of deserializing member.</dd><dt>inner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />The inner exception.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationExceptions_NewTypeCannotDeserialize">NewTypeCannotDeserialize Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />