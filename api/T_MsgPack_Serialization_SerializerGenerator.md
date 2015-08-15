# SerializerGenerator Class
 

Provides pre-compiled serialier assembly generation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.SerializerGenerator<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public class SerializerGenerator
```

**VB**<br />
``` VB
Public Class SerializerGenerator
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
```

**C++**<br />
``` C++
public ref class SerializerGenerator
```

**F#**<br />
``` F#
type SerializerGenerator =  class end
```

The SerializerGenerator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator__ctor">SerializerGenerator(AssemblyName)</a></td><td> **Obsolete. **
Initializes a new instance of the SerializerGenerator class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator__ctor_1">SerializerGenerator(Type, AssemblyName)</a></td><td> **Obsolete. **
Initializes a new instance of the SerializerGenerator class.</td></tr></table>&nbsp;
<a href="#serializergenerator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerGenerator_AssemblyName">AssemblyName</a></td><td> **Obsolete. **
Gets the name of the assembly to be generated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerGenerator_Method">Method</a></td><td> **Obsolete. **
Gets or sets the <a href="T_MsgPack_Serialization_SerializationMethod">SerializationMethod</a> which indicates serialization method to be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerGenerator_RootType">RootType</a></td><td> **Obsolete. **
Gets the type of the root object which will be serialized/deserialized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_SerializerGenerator_TargetTypes">TargetTypes</a></td><td> **Obsolete. **
Gets target types will be generated dedicated serializers.</td></tr></table>&nbsp;
<a href="#serializergenerator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateAssembly">GenerateAssembly(SerializerAssemblyGenerationConfiguration, IEnumerable(Type))</a></td><td>
Generates an assembly which contains auto-generated serializer types for specified types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateAssembly_1">GenerateAssembly(SerializerAssemblyGenerationConfiguration, Type[])</a></td><td>
Generates an assembly which contains auto-generated serializer types for specified types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateAssemblyFile">GenerateAssemblyFile()</a></td><td> **Obsolete. **
Generates the serializer assembly and save it to current directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateAssemblyFile_1">GenerateAssemblyFile(String)</a></td><td> **Obsolete. **
Generates the serializer assembly and save it to specified directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateCode_2">GenerateCode(IEnumerable(Type))</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with default configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateCode_3">GenerateCode(Type[])</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with default configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateCode">GenerateCode(SerializerCodeGenerationConfiguration, IEnumerable(Type))</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with specified configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateCode_1">GenerateCode(SerializerCodeGenerationConfiguration, Type[])</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with specified configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerCodeAssembly">GenerateSerializerCodeAssembly(SerializerAssemblyGenerationConfiguration, IEnumerable(Type))</a></td><td>
Generates an assembly which contains auto-generated serializer types for specified types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerCodeAssembly_1">GenerateSerializerCodeAssembly(SerializerAssemblyGenerationConfiguration, Type[])</a></td><td>
Generates an assembly which contains auto-generated serializer types for specified types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerSourceCodes_2">GenerateSerializerSourceCodes(IEnumerable(Type))</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with default configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerSourceCodes_3">GenerateSerializerSourceCodes(Type[])</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with default configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerSourceCodes">GenerateSerializerSourceCodes(SerializerCodeGenerationConfiguration, IEnumerable(Type))</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with specified configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerGenerator_GenerateSerializerSourceCodes_1">GenerateSerializerSourceCodes(SerializerCodeGenerationConfiguration, Type[])</a></td><td>
Generates source codes which implement auto-generated serializer types for specified types with specified configuration.</td></tr></table>&nbsp;
<a href="#serializergenerator-class">Back to Top</a>

## Remarks
Currently, generated assembly has some restrictions:
&nbsp;<ul><li>The type name cannot be customize. It always to be `MsgPack.Serialization.EmittingSerializers.Generated.<ESCAPED_TARGET_NAME>Serializer`. Note that the `ESCAPED_TARGET_NAME` is the string generated by replacing type delimiters with undersecore ('_').</li><li>The assembly cannot be used on WinRT because</li></ul>&nbsp;
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>You should <strong>NOT</strong> assume at all like class hierarchy of generated type, its implementing interfaces, custom attributes, or dependencies. They subject to be changed in the future. If you want to get such fine grained control for them, you should implement own hand made serializers.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />