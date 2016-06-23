# IMetadataReader.GetAttributes(*T*) Method (MemberInfo, Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns custom attributes applied to provided type member.

**Namespace:**&nbsp;<a href="N_CodeJam_Metadata">CodeJam.Metadata</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
T[] GetAttributes<T>(
	MemberInfo memberInfo,
	bool inherit = true
)
where T : Attribute

```

**VB**<br />
``` VB
Function GetAttributes(Of T As Attribute) ( 
	memberInfo As MemberInfo,
	Optional inherit As Boolean = true
) As T()
```

**F#**<br />
``` F#
abstract GetAttributes : 
        memberInfo : MemberInfo * 
        ?inherit : bool 
(* Defaults:
        let _inherit = defaultArg inherit true
*)
-> 'T[]  when 'T : Attribute

```


#### Parameters
&nbsp;<dl><dt>memberInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">System.Reflection.MemberInfo</a><br />Type member.</dd><dt>inherit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br /><b>true</b> to search this member's inheritance chain to find the attributes; otherwise, <b>false</b>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of attribute to search for. Only attributes that are assignable to this member are returned.</dd></dl>

#### Return Value
Type: *T*[]<br />Array of custom attributes.

## See Also


#### Reference
<a href="T_CodeJam_Metadata_IMetadataReader">IMetadataReader Interface</a><br /><a href="Overload_CodeJam_Metadata_IMetadataReader_GetAttributes">GetAttributes Overload</a><br /><a href="N_CodeJam_Metadata">CodeJam.Metadata Namespace</a><br />