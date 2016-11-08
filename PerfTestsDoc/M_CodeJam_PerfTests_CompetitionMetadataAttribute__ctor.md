# CompetitionMetadataAttribute Constructor 
 

Constructor for competition metadata attribute.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public CompetitionMetadataAttribute(
	string metadataResourceName
)
```

**VB**<br />
``` VB
Public Sub New ( 
	metadataResourceName As String
)
```

**F#**<br />
``` F#
new : 
        metadataResourceName : string -> CompetitionMetadataAttribute
```

<br />

#### Parameters
&nbsp;<dl><dt>metadataResourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the resource containing xml document with competition limits. If the <a href="P_CodeJam_PerfTests_CompetitionMetadataAttribute_MetadataResourcePath">MetadataResourcePath</a> is not set the resource file should be placed in the direcory with the source file for the benchmark. See remarks section at attribute documentation for detailed example.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_CompetitionMetadataAttribute">CompetitionMetadataAttribute Class</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />