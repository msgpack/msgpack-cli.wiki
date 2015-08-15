# SerializerGenerator.Method Property 
 

**Note: This API is now obsolete.**

Gets or sets the <a href="T_MsgPack_Serialization_SerializationMethod">SerializationMethod</a> which indicates serialization method to be used.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static methods instead.")]
public SerializationMethod Method { get; set; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static methods instead.")>
Public Property Method As SerializationMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
Dim value As SerializationMethod

value = instance.Method

instance.Method = value
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static methods instead.")]
property SerializationMethod Method {
	SerializationMethod get ();
	void set (SerializationMethod value);
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static methods instead.")>]
member Method : SerializationMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationMethod">SerializationMethod</a><br />The <a href="T_MsgPack_Serialization_SerializationMethod">SerializationMethod</a> which indicates serialization method to be used.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />