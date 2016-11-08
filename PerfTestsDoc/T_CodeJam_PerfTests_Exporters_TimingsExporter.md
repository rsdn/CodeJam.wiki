# TimingsExporter Class
 

Exporter that creates .csv files with timings for all runs in the competition.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;ExporterBase<br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Exporters.TimingsExporter<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Exporters">CodeJam.PerfTests.Exporters</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class TimingsExporter : ExporterBase
```

**VB**<br />
``` VB
Public Class TimingsExporter
	Inherits ExporterBase
```

**F#**<br />
``` F#
type TimingsExporter =  
    class
        inherit ExporterBase
    end
```

<br />
The TimingsExporter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Exporters_TimingsExporter_FileCaption">FileCaption</a></td><td>
File caption.
 (Overrides ExporterBase.FileCaption.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Exporters_TimingsExporter_FileExtension">FileExtension</a></td><td>
File extension.
 (Overrides ExporterBase.FileExtension.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>FileNameSuffix</td><td> (Inherited from ExporterBase.)</td></tr></table>&nbsp;
<a href="#timingsexporter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ExportToFiles</td><td> (Inherited from ExporterBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Exporters_TimingsExporter_ExportToLog">ExportToLog</a></td><td>
Exports to log.
 (Overrides ExporterBase.ExportToLog(Summary, ILogger).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#timingsexporter-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Exporters_TimingsExporter_Instance">Instance</a></td><td>
The default instance of the exporter.</td></tr></table>&nbsp;
<a href="#timingsexporter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Exporters">CodeJam.PerfTests.Exporters Namespace</a><br />IExporter<br />