# MessagePackObjectDictionary.ContainsValue Method 
 

Determines whether the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> contains an element with the specified value.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool ContainsValue(
	MessagePackObject value
)
```

**VB**<br />
``` VB
Public Function ContainsValue ( 
	value As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim value As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.ContainsValue(value)
```

**C++**<br />
``` C++
public:
bool ContainsValue(
	MessagePackObject value
)
```

**F#**<br />
``` F#
member ContainsValue : 
        value : MessagePackObject -> bool 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The value to locate in the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> contains an element with the value; otherwise, `false`.

## Remarks
This method approaches an O(<em>N</em>) operation where <em>N</em> is <a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a>.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />