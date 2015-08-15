# Unpacker.LastReadData Property 
 

Gets a last unpacked data.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual MessagePackObject LastReadData { get; protected set; }
```

**VB**<br />
``` VB
Public Overridable Property LastReadData As MessagePackObject
	Get
	Protected Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As MessagePackObject

value = instance.LastReadData

instance.LastReadData = value
```

**C++**<br />
``` C++
public:
virtual property MessagePackObject LastReadData {
	MessagePackObject get ();
	protected: void set (MessagePackObject value);
}
```

**F#**<br />
``` F#
abstract LastReadData : MessagePackObject with get, set
override LastReadData : MessagePackObject with get, set
```


#### Property Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />A last unpacked data. Initial value is <a href="F_MsgPack_MessagePackObject_Nil">Nil</a>.

## Remarks
If you use any of direct APIs (methods which return non-<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>), then this property to be invalidated. Note that the actual value of invalidated this property is undefined.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />