# MessagePackDateTimeMemberAttribute Class
 

Marks that this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a> typed member has special characteristics on MessagePack serialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_self">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.MessagePackDateTimeMemberAttribute<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, Inherited = true, 
	AllowMultiple = false)]
public sealed class MessagePackDateTimeMemberAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Property Or AttributeTargets.Field, Inherited := true, 
	AllowMultiple := false)>
Public NotInheritable Class MessagePackDateTimeMemberAttribute
	Inherits Attribute
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackDateTimeMemberAttribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Property|AttributeTargets::Field, Inherited = true, 
	AllowMultiple = false)]
public ref class MessagePackDateTimeMemberAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, Inherited = true, 
	AllowMultiple = false)>]
type MessagePackDateTimeMemberAttribute =  
    class
        inherit Attribute
    end
```

The MessagePackDateTimeMemberAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackDateTimeMemberAttribute__ctor">MessagePackDateTimeMemberAttribute</a></td><td>
Initializes a new instance of the MessagePackDateTimeMemberAttribute class.</td></tr></table>&nbsp;
<a href="#messagepackdatetimememberattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_MessagePackDateTimeMemberAttribute_DateTimeConversionMethod">DateTimeConversionMethod</a></td><td>
Gets or sets the default serialization method for this enum typed member.</td></tr></table>&nbsp;
<a href="#messagepackdatetimememberattribute-class">Back to Top</a>

## Remarks
If this attributes is used for incompatible typed members, this attribute will be ignored.

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />