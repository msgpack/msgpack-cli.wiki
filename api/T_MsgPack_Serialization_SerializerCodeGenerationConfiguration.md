# SerializerCodeGenerationConfiguration Class
 

Represents configuration for serializer code generation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.SerializerCodeGenerationConfiguration<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class SerializerCodeGenerationConfiguration
```

**VB**<br />
``` VB
Public NotInheritable Class SerializerCodeGenerationConfiguration
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationConfiguration
```

**C++**<br />
``` C++
public ref class SerializerCodeGenerationConfiguration sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SerializerCodeGenerationConfiguration =  class end
```

The SerializerCodeGenerationConfiguration type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerCodeGenerationConfiguration__ctor">SerializerCodeGenerationConfiguration</a></td><td>
Initializes a new instance of the SerializerCodeGenerationConfiguration class.</td></tr></table>&nbsp;
<a href="#serializercodegenerationconfiguration-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_CodeIndentString">CodeIndentString</a></td><td>
Gets or sets the indentation string for code generation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_EnumSerializationMethod">EnumSerializationMethod</a></td><td>
Gets or sets the default enum serialization method for generating enum type serializers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_IsInternalToMsgPackLibrary">IsInternalToMsgPackLibrary</a></td><td>
Gets or sets a value indicating whether the generated serializers will be internal to MsgPack library itself.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_IsRecursive">IsRecursive</a></td><td>
Gets or sets a value indicating whether recursively generates dependent types which do not have built-in serializer or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_Language">Language</a></td><td>
Gets or sets the language identifier for code generation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_Namespace">Namespace</a></td><td>
Gets or sets the namespace of generated classes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_OutputDirectory">OutputDirectory</a></td><td>
Gets or sets the output directory for generated source codes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_PreferReflectionBasedSerializer">PreferReflectionBasedSerializer</a></td><td>
Gets or sets a value indicating whether prefer reflection based collection serializers instead of dyhnamic generated serializers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerCodeGenerationConfiguration_SerializationMethod">SerializationMethod</a></td><td>
Gets or sets the serialization method to pack object.</td></tr></table>&nbsp;
<a href="#serializercodegenerationconfiguration-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />