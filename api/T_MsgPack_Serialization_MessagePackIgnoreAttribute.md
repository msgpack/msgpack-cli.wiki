# MessagePackIgnoreAttribute Class
 

Marks the field or the property should not be serialized/deserialized with MessagePack for CLI serialization mechanism.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_self">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.MessagePackIgnoreAttribute<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, Inherited = false, 
	AllowMultiple = true)]
public sealed class MessagePackIgnoreAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Property Or AttributeTargets.Field, Inherited := false, 
	AllowMultiple := true)>
Public NotInheritable Class MessagePackIgnoreAttribute
	Inherits Attribute
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackIgnoreAttribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Property|AttributeTargets::Field, Inherited = false, 
	AllowMultiple = true)]
public ref class MessagePackIgnoreAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, Inherited = false, 
	AllowMultiple = true)>]
type MessagePackIgnoreAttribute =  
    class
        inherit Attribute
    end
```

The MessagePackIgnoreAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackIgnoreAttribute__ctor">MessagePackIgnoreAttribute</a></td><td>
Initializes a new instance of the MessagePackIgnoreAttribute class.</td></tr></table>&nbsp;
<a href="#messagepackignoreattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />