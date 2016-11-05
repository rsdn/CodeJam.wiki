# CodeJam Namespace
 


The CodeJam namespace contains classes that contains commonly-used functionality.

Classes also provide some useful algorithms, common assertion methods, helpers for <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, useful <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> instances.



## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Algorithms">Algorithms</a></td><td>
Miscellaneous algorithms</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Code">Code</a></td><td>
Assertions class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_CodeExceptions">CodeExceptions</a></td><td>
Exception factory class</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_DebugCode">DebugCode</a></td><td>
Debug-time assertions class. Common constants</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_DebugEnumCode">DebugEnumCode</a></td><td>
Enum assertions class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Disposable">Disposable</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_DisposableExtensions">DisposableExtensions</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_EnumCode">EnumCode</a></td><td>
Enum assertions class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_EnumCodeExceptions">EnumCodeExceptions</a></td><td>
Enum exception factory class</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_EnumHelper">EnumHelper</a></td><td>
Extension methods for Enum types</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ExceptionExtensions">ExceptionExtensions</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> class extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Fn">Fn</a></td><td>
Helper methods for <a href="M_CodeJam_Fn_Func__1">Func(TResult)(Func(TResult))</a> and  delegates.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Fn_1">Fn(T)</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_HashCode">HashCode</a></td><td>
Hash code helper methods.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_HGlobal">HGlobal</a></td><td>
HGlobal wrapper.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_HGlobalScope">HGlobalScope</a></td><td>
Wraps <a href="http://msdn2.microsoft.com/en-us/library/5cyb68cy" target="_blank">AllocHGlobal(IntPtr)</a> and <a href="http://msdn2.microsoft.com/en-us/library/kw4c5wa0" target="_blank">FreeHGlobal(IntPtr)</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_HGlobalScope_1">HGlobalScope(T)</a></td><td>
Wraps Mashal.AllocHGlobal and Marshal.FreeHGlobal using generic.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Lazy">Lazy</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/dd642331" target="_blank">Lazy(T)</a> class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Memory">Memory</a></td><td>
The utility class for working with arrays of primitive types.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_NullableHelper">NullableHelper</a></td><td>
Helper method for nullable types.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Option">Option</a></td><td>
Methods to work with <a href="T_CodeJam_Option">Option</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Option_1">Option(T)</a></td><td>
Represents an optional value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Option_1_None">Option(T).None</a></td><td>
Represents an Option without value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Option_1_Some">Option(T).Some</a></td><td>
Represents an Option with value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ValueOption">ValueOption</a></td><td>
Methods to work with <a href="T_CodeJam_ValueOption">ValueOption</a></td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Disposable_EmptyDisposable">Disposable.EmptyDisposable</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> implementation with no action on <a href="M_CodeJam_Disposable_EmptyDisposable_Dispose">Dispose()</a></td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueOption_1">ValueOption(T)</a></td><td>
Represents a value type that can be assigned null.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_IOption_1">IOption(T)</a></td><td><a href="T_CodeJam_Option_1">Option(T)</a> and <a href="T_CodeJam_ValueOption_1">ValueOption(T)</a> common interface.</td></tr></table>&nbsp;
