# Unpacker.Data Property 
 

**Note: This API is now obsolete.**

Gets a last unpacked data.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Consumer should not use this property. Query LastReadData instead.")]
public abstract Nullable<MessagePackObject> Data { get; protected set; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Consumer should not use this property. Query LastReadData instead.")>
Public MustOverride Property Data As Nullable(Of MessagePackObject)
	Get
	Protected Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As Nullable(Of MessagePackObject)

value = instance.Data

instance.Data = value
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Consumer should not use this property. Query LastReadData instead.")]
virtual property Nullable<MessagePackObject> Data {
	Nullable<MessagePackObject> get () abstract;
	protected: void set (Nullable<MessagePackObject> value) abstract;
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Consumer should not use this property. Query LastReadData instead.")>]
abstract Data : Nullable<MessagePackObject> with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />A last unpacked data.

## Remarks
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>In default implementation, this property never returning `null` even if it had not been unpacked any objects.</td></tr></table>&nbsp;
If you use any of direct APIs (methods which return non-<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>), then this property to be invalidated. Note that the actual value of invalidated this property is undefined.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />