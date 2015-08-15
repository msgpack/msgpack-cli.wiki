# SerializerCodeGenerationConfiguration.IsInternalToMsgPackLibrary Property 
 

Gets or sets a value indicating whether the generated serializers will be internal to MsgPack library itself.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsInternalToMsgPackLibrary { get; set; }
```

**VB**<br />
``` VB
Public Property IsInternalToMsgPackLibrary As Boolean
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationConfiguration
Dim value As Boolean

value = instance.IsInternalToMsgPackLibrary

instance.IsInternalToMsgPackLibrary = value
```

**C++**<br />
``` C++
public:
property bool IsInternalToMsgPackLibrary {
	bool get ();
	void set (bool value);
}
```

**F#**<br />
``` F#
member IsInternalToMsgPackLibrary : bool with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the generated serializers are internal to MsgPack library itself; otherwise, `false`.

## Remarks
When you use MsgPack in Unity3D, you can import the library in source code form to your assets. And, you may also import generated serializers together, then the generated serializers and MsgPack library will be same assembly ultimately. It causes compilation error because some of overriding members have accessbility `FamilyOrAssembly`(`protected internal` in C#), so the generated source code must have the accessibility when and only when they will be same assembly as MsgPack library itself.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationConfiguration">SerializerCodeGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />