# MessagePackObject Constructor (IList(MessagePackObject), Boolean)
 

Initializes a new instance wraps <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject(
	IList<MessagePackObject> value,
	bool isImmutable
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As IList(Of MessagePackObject),
	isImmutable As Boolean
)
```

**VB Usage**<br />
``` VB Usage
Dim value As IList(Of MessagePackObject)
Dim isImmutable As Boolean

Dim instance As New MessagePackObject(value, isImmutable)
```

**C++**<br />
``` C++
public:
MessagePackObject(
	IList<MessagePackObject>^ value, 
	bool isImmutable
)
```

**F#**<br />
``` F#
new : 
        value : IList<MessagePackObject> * 
        isImmutable : bool -> MessagePackObject
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">System.Collections.Generic.IList</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The collection to be copied or used.</dd><dt>isImmutable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />`true` if the *value* is immutable collection; othereise, `false`.</dd></dl>

## Remarks
When the collection is truely immutable or dedicated, you can specify `true` to the *isImmutable*. When *isImmutable* is `true`, this constructor does not copy its contents, or copies its contents otherwise.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Note that both of IReadOnlyList and <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_self">ReadOnlyCollection(T)</a> is NOT immutable because the modification to the underlying collection will be reflected to the read-only collection.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject__ctor">MessagePackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />