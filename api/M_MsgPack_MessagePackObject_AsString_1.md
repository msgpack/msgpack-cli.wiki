# MessagePackObject.AsString Method (Encoding)
 

Gets the underlying value as string encoded with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string AsString(
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Function AsString ( 
	encoding As Encoding
) As String
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim encoding As Encoding
Dim returnValue As String

returnValue = instance.AsString(encoding)
```

**C++**<br />
``` C++
public:
String^ AsString(
	Encoding^ encoding
)
```

**F#**<br />
``` F#
member AsString : 
        encoding : Encoding -> string 

```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br />\[Missing <param name="encoding"/> documentation for "M:MsgPack.MessagePackObject.AsString(System.Text.Encoding)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The string. Note that some <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> returns `null` if the binary is not valid encoded string.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_AsString">AsString Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />