# SerializerGenerator.GenerateAssemblyFile Method 
 

**Note: This API is now obsolete.**

Generates the serializer assembly and save it to current directory.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static GenerateAssembly method instead.")]
public void GenerateAssemblyFile()
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static GenerateAssembly method instead.")>
Public Sub GenerateAssemblyFile
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator

instance.GenerateAssemblyFile()
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static GenerateAssembly method instead.")]
void GenerateAssemblyFile()
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static GenerateAssembly method instead.")>]
member GenerateAssemblyFile : unit -> unit 

```


#### Return Value
Type: <br />The path of generated files.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_self">IOException</a></td><td>Some I/O error is occurred on saving assembly file.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerGenerator_GenerateAssemblyFile">GenerateAssemblyFile Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />