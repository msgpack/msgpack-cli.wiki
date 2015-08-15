# MessagePackDateTimeMemberAttribute.DateTimeConversionMethod Property 
 

Gets or sets the default serialization method for this enum typed member.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public DateTimeMemberConversionMethod DateTimeConversionMethod { get; set; }
```

**VB**<br />
``` VB
Public Property DateTimeConversionMethod As DateTimeMemberConversionMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackDateTimeMemberAttribute
Dim value As DateTimeMemberConversionMethod

value = instance.DateTimeConversionMethod

instance.DateTimeConversionMethod = value
```

**C++**<br />
``` C++
public:
property DateTimeMemberConversionMethod DateTimeConversionMethod {
	DateTimeMemberConversionMethod get ();
	void set (DateTimeMemberConversionMethod value);
}
```

**F#**<br />
``` F#
member DateTimeConversionMethod : DateTimeMemberConversionMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_DateTimeMemberConversionMethod">DateTimeMemberConversionMethod</a><br />The default serialization method for this enum typed member. Note that the method for the enum type will be overrided with this.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackDateTimeMemberAttribute">MessagePackDateTimeMemberAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />