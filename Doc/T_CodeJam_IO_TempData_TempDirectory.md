# TempData.TempDirectory Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Wraps reference on a temp directory meant to be deleted on dispose


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_IO_TempData_TempBase">CodeJam.IO.TempData.TempBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.IO.TempData.TempDirectory<br />
**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public sealed class TempDirectory : TempData.TempBase
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class TempDirectory
	Inherits TempData.TempBase
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<PublicAPIAttribute>]
type TempDirectory =  
    class
        inherit TempData.TempBase
    end
```

The TempData.TempDirectory type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IO_TempData_TempDirectory__ctor">TempData.TempDirectory</a></td><td>
Initialize instance.</td></tr></table>&nbsp;
<a href="#tempdata.tempdirectory-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IO_TempData_TempDirectory_Info">Info</a></td><td>
DirectoryInfo object</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IO_TempData_TempBase_Path">Path</a></td><td>
Temp path.
 (Inherited from <a href="T_CodeJam_IO_TempData_TempBase">TempData.TempBase</a>.)</td></tr></table>&nbsp;
<a href="#tempdata.tempdirectory-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_Dispose">Dispose()</a></td><td>
Delete the temp file|directory
 (Inherited from <a href="T_CodeJam_IO_TempData_TempBase">TempData.TempBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#tempdata.tempdirectory-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />