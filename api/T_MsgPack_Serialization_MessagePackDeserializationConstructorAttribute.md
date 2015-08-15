# MessagePackDeserializationConstructorAttribute Class
 

Marks this constructor used as deserialization constructor.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_self">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.MessagePackDeserializationConstructorAttribute<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Constructor)]
public sealed class MessagePackDeserializationConstructorAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Constructor)>
Public NotInheritable Class MessagePackDeserializationConstructorAttribute
	Inherits Attribute
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackDeserializationConstructorAttribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Constructor)]
public ref class MessagePackDeserializationConstructorAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Constructor)>]
type MessagePackDeserializationConstructorAttribute =  
    class
        inherit Attribute
    end
```

The MessagePackDeserializationConstructorAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackDeserializationConstructorAttribute__ctor">MessagePackDeserializationConstructorAttribute</a></td><td>
Initializes a new instance of the MessagePackDeserializationConstructorAttribute class.</td></tr></table>&nbsp;
<a href="#messagepackdeserializationconstructorattribute-class">Back to Top</a>

## Remarks

This attribute only used once per type. If there are multiple constructors marked with this attribute in the type, <a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a> will be onccured in serializer generation.

Marking with this attribute is not required to generate serializer which uses constructor in deserialization, but this attribute is available in following purposes:
&nbsp;<ul><li>
Indicating force constructor deserialization instead of member deserialization. The serializer generation prefer member (that is using property setters and fields) deserialization as possible. You can indicate to forcibly use constructor even when there are any setters/writable fields.

If you do not specify this attribute in this case, member deserialization strategy will be used.</li><li>
Clarify the constructor which wil be used in deserialization when there are multiple constructors declared in the type. Although the serializer generator avoids default constructor and non-public constructors, it cannot resolve target constructor when there are multiple candidates (that is, public, parameterized constructors).

If you do not specify this attribute in this case, serializer generator throws <a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a>.</li></ul>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />