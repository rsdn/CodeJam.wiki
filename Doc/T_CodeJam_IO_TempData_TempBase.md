# TempData.TempBase Class
 

Base class for temp file|directory objects. Contains logic to proof the removal will be performed even on resource leak.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.IO.TempData.TempBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_IO_TempData_TempDirectory">CodeJam.IO.TempData.TempDirectory</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_IO_TempData_TempFile">CodeJam.IO.TempData.TempFile</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public abstract class TempBase : CriticalFinalizerObject, 
	IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class TempBase
	Inherits CriticalFinalizerObject
	Implements IDisposable
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type TempBase =  
    class
        inherit CriticalFinalizerObject
        interface IDisposable
    end
```

The TempData.TempBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_IO_TempData_TempBase__ctor">TempData.TempBase</a></td><td>
Initializes a new instance of the TempData.TempBase class.</td></tr></table>&nbsp;
<a href="#tempdata.tempbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IO_TempData_TempBase_Path">Path</a></td><td>
Temp path.</td></tr></table>&nbsp;
<a href="#tempdata.tempbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_AssertNotDisposed">AssertNotDisposed</a></td><td>
Assertion on object dispose</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_IO_TempData_TempBase_DebugAssertValidPath">DebugAssertValidPath</a></td><td>
Checks that the path is valid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_Dispose">Dispose()</a></td><td>
Delete the temp file|directory</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_Dispose_1">Dispose(Boolean)</a></td><td>
Dispose pattern implementation - overridable part</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_DisposePath">DisposePath</a></td><td>
Temp path disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_Finalize">Finalize</a></td><td>
Finalize instance
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/1tfw4dbf" target="_blank">CriticalFinalizerObject.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IO_TempData_TempBase_SuppressDelete">SuppressDelete</a></td><td>
Suppresses item deletion on dispose.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#tempdata.tempbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />