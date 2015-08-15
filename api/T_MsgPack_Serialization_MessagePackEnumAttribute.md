# MessagePackEnumAttribute Class
 

Marks that this enum type has special characteristics on MessagePack serialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_self">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.MessagePackEnumAttribute<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Enum, Inherited = false, AllowMultiple = false)]
public sealed class MessagePackEnumAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Enum, Inherited := false, AllowMultiple := false)>
Public NotInheritable Class MessagePackEnumAttribute
	Inherits Attribute
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackEnumAttribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Enum, Inherited = false, AllowMultiple = false)]
public ref class MessagePackEnumAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Enum, Inherited = false, AllowMultiple = false)>]
type MessagePackEnumAttribute =  
    class
        inherit Attribute
    end
```

The MessagePackEnumAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackEnumAttribute__ctor">MessagePackEnumAttribute</a></td><td>
Initializes a new instance of the MessagePackEnumAttribute class.</td></tr></table>&nbsp;
<a href="#messagepackenumattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_MessagePackEnumAttribute_SerializationMethod">SerializationMethod</a></td><td>
Gets or sets the default serialization method for this enum type.</td></tr></table>&nbsp;
<a href="#messagepackenumattribute-class">Back to Top</a>

## Remarks
Enum types which are not marked with this attribute will be serialized as <a href="P_MsgPack_Serialization_SerializationContext_EnumSerializationMethod">EnumSerializationMethod</a> value.

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />