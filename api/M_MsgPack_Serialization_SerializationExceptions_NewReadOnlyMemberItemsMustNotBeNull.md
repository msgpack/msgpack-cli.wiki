# SerializationExceptions.NewReadOnlyMemberItemsMustNotBeNull Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that the unpacking value cannot be nil because the target member is read only and its type is collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewReadOnlyMemberItemsMustNotBeNull(
	string memberName
)
```

**VB**<br />
``` VB
Public Shared Function NewReadOnlyMemberItemsMustNotBeNull ( 
	memberName As String
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim memberName As String
Dim returnValue As Exception

returnValue = SerializationExceptions.NewReadOnlyMemberItemsMustNotBeNull(memberName)
```

**C++**<br />
``` C++
public:
static Exception^ NewReadOnlyMemberItemsMustNotBeNull(
	String^ memberName
)
```

**F#**<br />
``` F#
static member NewReadOnlyMemberItemsMustNotBeNull : 
        memberName : string -> Exception 

```


#### Parameters
&nbsp;<dl><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the member.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />