# SerializerGenerator Constructor (AssemblyName)
 

**Note: This API is now obsolete.**

Initializes a new instance of the <a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static methods instead.")]
public SerializerGenerator(
	AssemblyName assemblyName
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static methods instead.")>
Public Sub New ( 
	assemblyName As AssemblyName
)
```

**VB Usage**<br />
``` VB Usage
Dim assemblyName As AssemblyName

Dim instance As New SerializerGenerator(assemblyName)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static methods instead.")]
SerializerGenerator(
	AssemblyName^ assemblyName
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static methods instead.")>]
new : 
        assemblyName : AssemblyName -> SerializerGenerator
```


#### Parameters
&nbsp;<dl><dt>assemblyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/2swd849e" target="_self">System.Reflection.AssemblyName</a><br />Name of the assembly to be generated.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*assemblyName* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerGenerator__ctor">SerializerGenerator Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />