# UnpackingResult(*T*).Value Property 
 

Get retrieved value from the byte array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public T Value { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Value As T
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingResult
Dim value As T

value = instance.Value

```

**C++**<br />
``` C++
public:
property T Value {
	T get ();
}
```

**F#**<br />
``` F#
member Value : 'T with get

```


#### Property Value
Type: <a href="T_MsgPack_UnpackingResult_1">*T*</a><br />Retrieved value from the byte array. If <a href="P_MsgPack_UnpackingResult_1_ReadCount">ReadCount</a> equals to old offset, then a value of this property is not undefined.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T) Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />