# UnpackingResult(*T*).ReadCount Property 
 

Get read bytes count from input byte array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public int ReadCount { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ReadCount As Integer
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingResult
Dim value As Integer

value = instance.ReadCount

```

**C++**<br />
``` C++
public:
property int ReadCount {
	int get ();
}
```

**F#**<br />
``` F#
member ReadCount : int with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />Read bytes count from input byte array. If this value equals to old offset, then a value of <a href="P_MsgPack_UnpackingResult_1_Value">Value</a> property is not undifined.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T) Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />