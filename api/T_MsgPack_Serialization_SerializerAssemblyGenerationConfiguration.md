# SerializerAssemblyGenerationConfiguration Class
 

Represents configuration for pre-generated serializer assembly generation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.SerializerAssemblyGenerationConfiguration<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class SerializerAssemblyGenerationConfiguration
```

**VB**<br />
``` VB
Public NotInheritable Class SerializerAssemblyGenerationConfiguration
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerAssemblyGenerationConfiguration
```

**C++**<br />
``` C++
public ref class SerializerAssemblyGenerationConfiguration sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SerializerAssemblyGenerationConfiguration =  class end
```

The SerializerAssemblyGenerationConfiguration type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration__ctor">SerializerAssemblyGenerationConfiguration</a></td><td>
Initializes a new instance of the SerializerAssemblyGenerationConfiguration class.</td></tr></table>&nbsp;
<a href="#serializerassemblygenerationconfiguration-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_AssemblyName">AssemblyName</a></td><td>
Gets or sets the name of the assembly. This property is required.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_EnumSerializationMethod">EnumSerializationMethod</a></td><td>
Gets or sets the default enum serialization method for generating enum type serializers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_IsRecursive">IsRecursive</a></td><td>
Gets or sets a value indicating whether recursively generates dependent types which do not have built-in serializer or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_OutputDirectory">OutputDirectory</a></td><td>
Gets or sets the output directory for generated source codes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_PreferReflectionBasedSerializer">PreferReflectionBasedSerializer</a></td><td>
Gets or sets a value indicating whether prefer reflection based collection serializers instead of dyhnamic generated serializers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_SerializationMethod">SerializationMethod</a></td><td>
Gets or sets the serialization method to pack object.</td></tr></table>&nbsp;
<a href="#serializerassemblygenerationconfiguration-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />