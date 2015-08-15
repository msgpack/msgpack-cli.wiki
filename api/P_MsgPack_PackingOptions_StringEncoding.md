# PackingOptions.StringEncoding Property 
 

Get encoding for string.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Encoding StringEncoding { get; set; }
```

**VB**<br />
``` VB
Public Property StringEncoding As Encoding
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As PackingOptions
Dim value As Encoding

value = instance.StringEncoding

instance.StringEncoding = value
```

**C++**<br />
``` C++
public:
property Encoding^ StringEncoding {
	Encoding^ get ();
	void set (Encoding^ value);
}
```

**F#**<br />
``` F#
member StringEncoding : Encoding with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a><br /><a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> for string. Default is UTF-8 encoding without BOM.

## See Also


#### Reference
<a href="T_MsgPack_PackingOptions">PackingOptions Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />