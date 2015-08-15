# MessagePackRuntimeTupleItemTypeAttribute.ItemNumber Property 
 

Gets the target tuple item's number.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public int ItemNumber { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ItemNumber As Integer
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackRuntimeTupleItemTypeAttribute
Dim value As Integer

value = instance.ItemNumber

```

**C++**<br />
``` C++
public:
virtual property int ItemNumber {
	int get () sealed;
}
```

**F#**<br />
``` F#
abstract ItemNumber : int with get
override ItemNumber : int with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />The 1-based target tuple item's number.

## Remarks

If this value is not valid for the tuple, this whole instance should be ignored.

If same values are specified multiply, the result is undefined.


## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackRuntimeTupleItemTypeAttribute">MessagePackRuntimeTupleItemTypeAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />