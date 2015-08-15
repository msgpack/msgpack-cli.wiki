# MessagePackMemberAttribute.Name Property 
 

Gets or sets the name of this member.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string Name { get; set; }
```

**VB**<br />
``` VB
Public Property Name As String
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackMemberAttribute
Dim value As String

value = instance.Name

instance.Name = value
```

**C++**<br />
``` C++
public:
property String^ Name {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
member Name : string with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The name which will be used in map key on serialized MessagePack stream.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackMemberAttribute">MessagePackMemberAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />