# MessagePackKnownTupleItemTypeAttribute Class
 

Marks that the runtime type of specified item of the tuple should be encoded with closed type codes for polymorphism.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_self">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.MessagePackKnownTupleItemTypeAttribute<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, AllowMultiple = true)]
public sealed class MessagePackKnownTupleItemTypeAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Property Or AttributeTargets.Field, AllowMultiple := true)>
Public NotInheritable Class MessagePackKnownTupleItemTypeAttribute
	Inherits Attribute
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackKnownTupleItemTypeAttribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Property|AttributeTargets::Field, AllowMultiple = true)]
public ref class MessagePackKnownTupleItemTypeAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Property|AttributeTargets.Field, AllowMultiple = true)>]
type MessagePackKnownTupleItemTypeAttribute =  
    class
        inherit Attribute
    end
```

The MessagePackKnownTupleItemTypeAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute__ctor">MessagePackKnownTupleItemTypeAttribute</a></td><td>
Initializes a new instance of the MessagePackKnownTupleItemTypeAttribute class.</td></tr></table>&nbsp;
<a href="#messagepackknowntupleitemtypeattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute_BindingType">BindingType</a></td><td>
Gets the type of the binding <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a> for <a href="P_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute_TypeCode">TypeCode</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute_ItemNumber">ItemNumber</a></td><td>
Gets the target tuple item's number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute_TypeCode">TypeCode</a></td><td>
Gets a type code to be bound.</td></tr></table>&nbsp;
<a href="#messagepackknowntupleitemtypeattribute-class">Back to Top</a>

## Remarks
When you apply this attribute to a member, the item of tuple, will be serialized as 2 element array as [ <type-code>, <actual-value (array or map)>] format where the type-code is utf-8 encoded string representing type in your application (system) context. When you interop with other launages, the deserializer will be able to deserialize object which is actual type when serialized with interoperability.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>You must use one-to-one relationship between type-code and the type.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />