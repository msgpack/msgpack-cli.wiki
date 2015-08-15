# SerializationCompatibilityOptions.OneBoundDataMemberOrder Property 
 

Gets or sets a value indicating whether `System.Runtime.Serialization.DataMemberAttribute.Order` should be started with 1 instead of 0.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool OneBoundDataMemberOrder { get; set; }
```

**VB**<br />
``` VB
Public Property OneBoundDataMemberOrder As Boolean
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationCompatibilityOptions
Dim value As Boolean

value = instance.OneBoundDataMemberOrder

instance.OneBoundDataMemberOrder = value
```

**C++**<br />
``` C++
public:
property bool OneBoundDataMemberOrder {
	bool get ();
	void set (bool value);
}
```

**F#**<br />
``` F#
member OneBoundDataMemberOrder : bool with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if `System.Runtime.Serialization.DataMemberAttribute.Order` should be started with 1 instead of 0; otherwise, `false`. Default is `false`.

## Remarks
Using this value, you can switch between MessagePack for CLI and ProtoBuf.NET seamlessly.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationCompatibilityOptions">SerializationCompatibilityOptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />