# UnpackHelpers.GetEqualityComparer(*T*) Method 
 

Gets an <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_self">IEqualityComparer(T)</a> with platform safe fashion.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static IEqualityComparer<T> GetEqualityComparer<T>()

```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function GetEqualityComparer(Of T) As IEqualityComparer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As IEqualityComparer(Of T)

returnValue = UnpackHelpers.GetEqualityComparer()
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
generic<typename T>
static IEqualityComparer<T>^ GetEqualityComparer()
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member GetEqualityComparer : unit -> IEqualityComparer<'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type to be compared.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_self">IEqualityComparer</a>(*T*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_self">IEqualityComparer(T)</a> instance.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />