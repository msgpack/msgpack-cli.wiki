# ExtTypeCodeMapping Class
 

Implements mapping table between known ext type codes and names.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.ExtTypeCodeMapping<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class ExtTypeCodeMapping : IEnumerable<KeyValuePair<string, byte>>, 
	IEnumerable
```

**VB**<br />
``` VB
Public NotInheritable Class ExtTypeCodeMapping
	Implements IEnumerable(Of KeyValuePair(Of String, Byte)), 
	IEnumerable
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
```

**C++**<br />
``` C++
public ref class ExtTypeCodeMapping sealed : IEnumerable<KeyValuePair<String^, unsigned char>>, 
	IEnumerable
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ExtTypeCodeMapping =  
    class
        interface IEnumerable<KeyValuePair<string, byte>>
        interface IEnumerable
    end
```

The ExtTypeCodeMapping type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_ExtTypeCodeMapping_Item">Item</a></td><td>
Gets a mapped byte to the specified ext type name.</td></tr></table>&nbsp;
<a href="#exttypecodemapping-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ExtTypeCodeMapping_Add">Add</a></td><td>
Adds the known ext type mapping.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ExtTypeCodeMapping_Clear">Clear</a></td><td>
Clears all mappings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ExtTypeCodeMapping_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ExtTypeCodeMapping_Remove">Remove(Byte)</a></td><td>
Removes the mapping with specified code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ExtTypeCodeMapping_Remove_1">Remove(String)</a></td><td>
Removes the mapping with specified name.</td></tr></table>&nbsp;
<a href="#exttypecodemapping-class">Back to Top</a>

## Remarks
Well-known (pre-defined) ext type names are defined in <a href="T_MsgPack_KnownExtTypeName">KnownExtTypeName</a>, and their default mapped codes are found in <a href="T_MsgPack_KnownExtTypeCode">KnownExtTypeCode</a>.

## Thread Safety
Static members of this type are safe for multi-threaded operations. Instance members of this type are safe for multi-threaded operations. 

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />