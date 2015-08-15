# SerializerGenerator.GenerateSerializerCodeAssembly Method (SerializerAssemblyGenerationConfiguration, IEnumerable(Type))
 

Generates an assembly which contains auto-generated serializer types for specified types.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<SerializerCodeGenerationResult> GenerateSerializerCodeAssembly(
	SerializerAssemblyGenerationConfiguration configuration,
	IEnumerable<Type> targetTypes
)
```

**VB**<br />
``` VB
Public Shared Function GenerateSerializerCodeAssembly ( 
	configuration As SerializerAssemblyGenerationConfiguration,
	targetTypes As IEnumerable(Of Type)
) As IEnumerable(Of SerializerCodeGenerationResult)
```

**VB Usage**<br />
``` VB Usage
Dim configuration As SerializerAssemblyGenerationConfiguration
Dim targetTypes As IEnumerable(Of Type)
Dim returnValue As IEnumerable(Of SerializerCodeGenerationResult)

returnValue = SerializerGenerator.GenerateSerializerCodeAssembly(configuration, 
	targetTypes)
```

**C++**<br />
``` C++
public:
static IEnumerable<SerializerCodeGenerationResult^>^ GenerateSerializerCodeAssembly(
	SerializerAssemblyGenerationConfiguration^ configuration, 
	IEnumerable<Type^>^ targetTypes
)
```

**F#**<br />
``` F#
static member GenerateSerializerCodeAssembly : 
        configuration : SerializerAssemblyGenerationConfiguration * 
        targetTypes : IEnumerable<Type> -> IEnumerable<SerializerCodeGenerationResult> 

```


#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">MsgPack.Serialization.SerializerAssemblyGenerationConfiguration</a><br />The <a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration</a> which holds required <a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_AssemblyName">AssemblyName</a> and optional settings.</dd><dt>targetTypes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>)<br />The target types where serializer types to be generated.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">IEnumerable</a>(<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult</a>)<br />A <a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult</a> collection which correspond to codes generated to *targetTypes*. All <a href="P_MsgPack_Serialization_SerializerCodeGenerationResult_FilePath">FilePath</a> properties of items will be same and will point to generated DLL file.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*configuration* is `null`. Or, *targetTypes* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td><a href="P_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration_AssemblyName">AssemblyName</a> of *configuration* is not set correctly.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to generate a serializer because of *targetTypes*.</td></tr></table>

## Remarks
Serializer types for dependent types which are refered from specified *targetTypes* are automatically generated.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerGenerator_GenerateSerializerCodeAssembly">GenerateSerializerCodeAssembly Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />