# TempData Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Methods to work with temporary data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.IO.TempData<br />
**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class TempData
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class TempData
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<PublicAPIAttribute>]
type TempData =  class end
```

The TempData type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_CreateDirectory">CreateDirectory</a></td><td>
Creates temp directory and returns <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to free it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_CreateFile">CreateFile()</a></td><td>
Creates temp file and return disposable handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_CreateFile_1">CreateFile(String, String)</a></td><td>
Creates temp file and return disposable handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_CreateFileStream">CreateFileStream(FileAccess)</a></td><td>
Creates stream and returns disposable handler.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_CreateFileStream_1">CreateFileStream(String, String, FileAccess)</a></td><td>
Creates stream and returns disposable handler.</td></tr></table>&nbsp;
<a href="#tempdata-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />