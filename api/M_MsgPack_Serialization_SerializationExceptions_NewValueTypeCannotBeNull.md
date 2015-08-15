# SerializationExceptions.NewValueTypeCannotBeNull Method (String, Type, Type)<strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that value type cannot be `null` on deserialization.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewValueTypeCannotBeNull(
	string name,
	Type memberType,
	Type declaringType
)
```

**VB**<br />
``` VB
Public Shared Function NewValueTypeCannotBeNull ( 
	name As String,
	memberType As Type,
	declaringType As Type
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim name As String
Dim memberType As Type
Dim declaringType As Type
Dim returnValue As Exception

returnValue = SerializationExceptions.NewValueTypeCannotBeNull(name, 
	memberType, declaringType)
```

**C++**<br />
``` C++
public:
static Exception^ NewValueTypeCannotBeNull(
	String^ name, 
	Type^ memberType, 
	Type^ declaringType
)
```

**F#**<br />
``` F#
static member NewValueTypeCannotBeNull : 
        name : string * 
        memberType : Type * 
        declaringType : Type -> Exception 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the member.</dd><dt>memberType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the member.</dd><dt>declaringType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type that declares the member.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationExceptions_NewValueTypeCannotBeNull">NewValueTypeCannotBeNull Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />