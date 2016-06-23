# MapperBuilder(*TFrom*, *TTo*).SetDeepCopy Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

If true, performs deep copy.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public MapperBuilder<TFrom, TTo> SetDeepCopy(
	Nullable<bool> deepCopy
)
```

**VB**<br />
``` VB
Public Function SetDeepCopy ( 
	deepCopy As Nullable(Of Boolean)
) As MapperBuilder(Of TFrom, TTo)
```

**F#**<br />
``` F#
member SetDeepCopy : 
        deepCopy : Nullable<bool> -> MapperBuilder<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>deepCopy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />If true, performs deep copy.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>)<br />Returns this mapper.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />