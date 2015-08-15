# SerializerGenerator.AssemblyName Property 
 

**Note: This API is now obsolete.**

Gets the name of the assembly to be generated.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static methods instead.")]
public AssemblyName AssemblyName { get; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static methods instead.")>
Public ReadOnly Property AssemblyName As AssemblyName
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
Dim value As AssemblyName

value = instance.AssemblyName

```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static methods instead.")]
property AssemblyName^ AssemblyName {
	AssemblyName^ get ();
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static methods instead.")>]
member AssemblyName : AssemblyName with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/2swd849e" target="_self">AssemblyName</a><br />The name of the assembly to be generated.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />