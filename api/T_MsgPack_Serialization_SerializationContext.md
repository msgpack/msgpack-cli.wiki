# SerializationContext Class<strong>This is intened to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Represents serialization context information for internal serialization logic.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.SerializationContext<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class SerializationContext
```

**VB**<br />
``` VB
Public NotInheritable Class SerializationContext
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
```

**C++**<br />
``` C++
public ref class SerializationContext sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SerializationContext =  class end
```

The SerializationContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext__ctor">SerializationContext()</a></td><td>
Initializes a new instance of the SerializationContext class with copy of <a href="M_MsgPack_Serialization_SerializerRepository_GetDefault">GetDefault()</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext__ctor_1">SerializationContext(PackerCompatibilityOptions)</a></td><td>
Initializes a new instance of the SerializationContext class with copy of <a href="M_MsgPack_Serialization_SerializerRepository_GetDefault_1">GetDefault(PackerCompatibilityOptions)</a> for specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.</td></tr></table>&nbsp;
<a href="#serializationcontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_CompatibilityOptions">CompatibilityOptions</a></td><td>
Gets the compatibility options.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a></td><td>
Gets or sets the default instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_DefaultCollectionTypes">DefaultCollectionTypes</a></td><td>
Gets the default collection types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_DefaultDateTimeConversionMethod">DefaultDateTimeConversionMethod</a></td><td>
Gets or sets the default <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> conversion methods of built-in serializers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_EnumSerializationMethod">EnumSerializationMethod</a></td><td>
Gets or sets the <a href="P_MsgPack_Serialization_SerializationContext_EnumSerializationMethod">EnumSerializationMethod</a> to determine default serialization strategy of enum types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_ExtTypeCodeMapping">ExtTypeCodeMapping</a></td><td>
Gets the current mapping table of ext type code.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_GeneratorOption">GeneratorOption</a></td><td>
Gets or sets the <a href="T_MsgPack_Serialization_SerializationMethodGeneratorOption">SerializationMethodGeneratorOption</a> to control code generation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_SerializationMethod">SerializationMethod</a></td><td>
Gets or sets the <a href="P_MsgPack_Serialization_SerializationContext_SerializationMethod">SerializationMethod</a> to determine serialization strategy.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializationContext_Serializers">Serializers</a></td><td>
Gets the current <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a>.</td></tr></table>&nbsp;
<a href="#serializationcontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializationContext_ConfigureClassic">ConfigureClassic</a></td><td>
Configures <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a> as new classic SerializationContext instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializationContext_CreateClassicContext">CreateClassicContext</a></td><td>
Creates a new SerializationContext which is configured as same as 0.5.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext_GetSerializer">GetSerializer(Type)</a></td><td>
Gets the serializer for the specified <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext_GetSerializer_1">GetSerializer(Type, Object)</a></td><td>
Gets the serializer for the specified <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1">GetSerializer(T)()</a></td><td>
Gets the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> with this instance without provider parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1_1">GetSerializer(T)(Object)</a></td><td>
Gets the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> with this instance.</td></tr></table>&nbsp;
<a href="#serializationcontext-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MsgPack_Serialization_SerializationContext_ResolveSerializer">ResolveSerializer</a></td><td>
Occurs when the context have not find appropriate registered nor built-in serializer for specified type.</td></tr></table>&nbsp;
<a href="#serializationcontext-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />