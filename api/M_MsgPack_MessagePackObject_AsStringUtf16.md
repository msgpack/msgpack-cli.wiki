# MessagePackObject.AsStringUtf16 Method 
 

Get underlying value as UTF-16 string.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string AsStringUtf16()
```

**VB**<br />
``` VB
Public Function AsStringUtf16 As String
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim returnValue As String

returnValue = instance.AsStringUtf16()
```

**C++**<br />
``` C++
public:
String^ AsStringUtf16()
```

**F#**<br />
``` F#
member AsStringUtf16 : unit -> string 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />Underlying string.

## Remarks
This method detects BOM. If BOM is not exist, them bytes should be Big-Endian UTF-16.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />