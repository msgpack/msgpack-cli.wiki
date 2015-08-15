# PackerCompatibilityOptions Enumeration
 

Defines compatibility options for <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PackerCompatibilityOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PackerCompatibilityOptions
```

**VB Usage**<br />
``` VB Usage
Dim instance As PackerCompatibilityOptions
```

**C++**<br />
``` C++
[FlagsAttribute]
public enum class PackerCompatibilityOptions
```

**F#**<br />
``` F#
[<FlagsAttribute>]
type PackerCompatibilityOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.PackerCompatibilityOptions.None">**None**</td><td>0</td><td>No compatibility options. <a href="T_MsgPack_Packer">Packer</a>s use newest behavior.</td></tr><tr><td /><td target="F:MsgPack.PackerCompatibilityOptions.PackBinaryAsRaw">**PackBinaryAsRaw**</td><td>1</td><td>Packs byte array as raw(str) value, and also prohibits usage of str8 type for legacy unpacker implementations.</td></tr><tr><td /><td target="F:MsgPack.PackerCompatibilityOptions.ProhibitExtendedTypeObjects">**ProhibitExtendedTypeObjects**</td><td>2</td><td>Prohibits usage of any ext types for legacy unpacker implementations.</td></tr><tr><td /><td target="F:MsgPack.PackerCompatibilityOptions.Classic">**Classic**</td><td>3</td><td><a href="T_MsgPack_Packer">Packer</a>s should be use classic behavior. That is, do not use str8 and any ext types, and byte arrays must be packed as raw.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />