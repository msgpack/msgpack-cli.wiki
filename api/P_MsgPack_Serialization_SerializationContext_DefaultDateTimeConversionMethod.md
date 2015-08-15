# SerializationContext.DefaultDateTimeConversionMethod Property 
 

Gets or sets the default <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> conversion methods of built-in serializers.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public DateTimeConversionMethod DefaultDateTimeConversionMethod { get; set; }
```

**VB**<br />
``` VB
Public Property DefaultDateTimeConversionMethod As DateTimeConversionMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim value As DateTimeConversionMethod

value = instance.DefaultDateTimeConversionMethod

instance.DefaultDateTimeConversionMethod = value
```

**C++**<br />
``` C++
public:
property DateTimeConversionMethod DefaultDateTimeConversionMethod {
	DateTimeConversionMethod get ();
	void set (DateTimeConversionMethod value);
}
```

**F#**<br />
``` F#
member DefaultDateTimeConversionMethod : DateTimeConversionMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_DateTimeConversionMethod">DateTimeConversionMethod</a><br />The default <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> conversion methods of built-in serializers. The default is Native.

## Remarks
As of 0.6, <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> value is serialized as its native representation instead of interoperable UTC milliseconds Unix epoc. This behavior solves some debugging problem and interop issues, but breaks compability. If you want to change this behavior, set this value to UnixEpoc.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />