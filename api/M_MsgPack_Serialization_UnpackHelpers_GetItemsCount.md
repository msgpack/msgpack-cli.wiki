# UnpackHelpers.GetItemsCount Method 
 

Gets the items count as <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static int GetItemsCount(
	Unpacker unpacker
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function GetItemsCount ( 
	unpacker As Unpacker
) As Integer
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim returnValue As Integer

returnValue = UnpackHelpers.GetItemsCount(unpacker)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static int GetItemsCount(
	Unpacker^ unpacker
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member GetItemsCount : 
        unpacker : Unpacker -> int 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />The items count as <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*unpacker* is `null.`</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>The items count is greater than <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_self">MaxValue</a>.</td></tr></table>

## Remarks
The items count of the collection can be between <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_self">MaxValue</a> and <a href="http://msdn2.microsoft.com/en-us/library/ax7as1fx" target="_self">MaxValue</a>, but most collections do not support so big count.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />