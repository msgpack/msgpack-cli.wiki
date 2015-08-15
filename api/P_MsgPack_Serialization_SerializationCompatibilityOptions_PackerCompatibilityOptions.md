# SerializationCompatibilityOptions.PackerCompatibilityOptions Property 
 

Gets or sets the PackerCompatibilityOptions.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public PackerCompatibilityOptions PackerCompatibilityOptions { get; set; }
```

**VB**<br />
``` VB
Public Property PackerCompatibilityOptions As PackerCompatibilityOptions
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationCompatibilityOptions
Dim value As PackerCompatibilityOptions

value = instance.PackerCompatibilityOptions

instance.PackerCompatibilityOptions = value
```

**C++**<br />
``` C++
public:
property PackerCompatibilityOptions PackerCompatibilityOptions {
	PackerCompatibilityOptions get ();
	void set (PackerCompatibilityOptions value);
}
```

**F#**<br />
``` F#
member PackerCompatibilityOptions : PackerCompatibilityOptions with get, set

```


#### Property Value
Type: <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a><br />The PackerCompatibilityOptions. The default is Classic.

## Remarks
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Changing this property value does not affect already built serializers -- especially built-in (default) serializers. You must specify PackerCompatibilityOptions enumeration to the constructor of <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> to change built-in serializers' behavior.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationCompatibilityOptions">SerializationCompatibilityOptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />