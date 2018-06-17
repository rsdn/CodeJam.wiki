# IoCodeExceptions Class
 

IO exception factory class


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.IO.IoCodeExceptions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class IoCodeExceptions
```

**VB**<br />
``` VB
Public NotInheritable Class IoCodeExceptions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type IoCodeExceptions =  class end
```

The IoCodeExceptions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentDirectoryExistsFileExpected">ArgumentDirectoryExistsFileExpected</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a> for missing file when there is a dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentDirectoryNotFound">ArgumentDirectoryNotFound</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a> for missing directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentFileExistsDirectoryExpected">ArgumentFileExistsDirectoryExpected</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a> for missing directory when there is a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentFileNotFound">ArgumentFileNotFound</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a> for missing file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentNotSimpleName">ArgumentNotSimpleName</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for invalid simple name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentNotVolumeOrDirectoryPath">ArgumentNotVolumeOrDirectoryPath</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> if path does not ends with one of path separator chars.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentNotWellFormedAbsolutePath">ArgumentNotWellFormedAbsolutePath</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for invalid full path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentNotWellFormedPath">ArgumentNotWellFormedPath</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for invalid path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_ArgumentRootedOrNotRelativePath">ArgumentRootedOrNotRelativePath</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for invalid relative path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_DirectoryExists">DirectoryExists</a></td><td>
Creates <a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException(String, Object[])</a> for directory that should not exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_FileExists">FileExists</a></td><td>
Creates <a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException(String, Object[])</a> for file that should not exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException</a></td><td>
Creates <a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException(String, Object[])</a>.</td></tr></table>&nbsp;
<a href="#iocodeexceptions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />