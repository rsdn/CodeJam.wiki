# HGlobalScope(*T*) Class
 

Wraps Mashal.AllocHGlobal and Marshal.FreeHGlobal using generic.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_HGlobalScope">CodeJam.HGlobalScope</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.HGlobalScope(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[SecurityCriticalAttribute]
public class HGlobalScope<T> : HGlobalScope
where T : struct, new()

```

**VB**<br />
``` VB
<SecurityCriticalAttribute>
Public Class HGlobalScope(Of T As {Structure, New})
	Inherits HGlobalScope
```

**F#**<br />
``` F#
[<SecurityCriticalAttribute>]
type HGlobalScope<'T when 'T : struct, new()> =  
    class
        inherit HGlobalScope
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:CodeJam.HGlobalScope`1"\]</dd></dl>&nbsp;
The HGlobalScope(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_HGlobalScope_1__ctor">HGlobalScope(T)()</a></td><td>
Default constructor, allocates memory with the size of *T*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_HGlobalScope_1__ctor_1">HGlobalScope(T)(Int32)</a></td><td>
Allocates memory from the unmanaged memory of the process by using the specified number of bytes.</td></tr></table>&nbsp;
<a href="#hglobalscope(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_HGlobalScope_Data">Data</a></td><td>
Pointer to data.
 (Inherited from <a href="T_CodeJam_HGlobalScope">HGlobalScope</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_HGlobalScope_Length">Length</a></td><td>
Length
 (Inherited from <a href="T_CodeJam_HGlobalScope">HGlobalScope</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_HGlobalScope_1_Value">Value</a></td><td>
Value</td></tr></table>&nbsp;
<a href="#hglobalscope(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_HGlobalScope_Dispose">Dispose</a></td><td>
Dispose method to free all resources.
 (Inherited from <a href="T_CodeJam_HGlobalScope">HGlobalScope</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_HGlobalScope_Finalize">Finalize</a></td><td>
Finalizer.
 (Inherited from <a href="T_CodeJam_HGlobalScope">HGlobalScope</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#hglobalscope(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />