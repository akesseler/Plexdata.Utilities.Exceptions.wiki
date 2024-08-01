# UInt64Extension.ThrowIfLessThan(*TException*) Method (UInt64, UInt64, String, String)
 

Throws if *value* is less than *minimum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfLessThan<TException>(
	this ulong value,
	ulong minimum,
	string parameter,
	string message
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.UInt64<br />The value to be checked.</dd><dt>minimum</dt><dd>Type: System.UInt64<br />The lower limit to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd><dt>message</dt><dd>Type: System.String<br />A message describing the error.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TException</dt><dd>The type of the exception to be thrown. Such an exception should have at least one constructor taking two strings as arguments, the first one for the *parameter* and the second one for the *message*.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type UInt64. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>Exception</td><td>An exception of type *TException* is throw if *value* is less than *minimum*. Such an exception must have at least one public constructor with two strings.</td></tr></table>

## Remarks
This method throws an exception of type *TException* if value of *value* is less than value of *minimum*. The value of *parameter* is used as first constructor argument and the value of *message* is used as second constructor argument.

## See Also


#### Reference
<a href="2752c3d8-4082-b128-997c-5ad5301b804f">UInt64Extension Class</a><br /><a href="d6a447c8-8718-51b8-ee21-d9cf2aeaee92">ThrowIfLessThan Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="7792c631-f389-3090-c0b0-814a310151cf">UInt64Extension.ThrowIfLessThan(UInt64, UInt64)</a><br /><a href="b5780e61-1b37-6c9e-7cf1-7db368834f29">UInt64Extension.ThrowIfLessThan(UInt64, UInt64, String)</a><br /><a href="f952a07a-6de3-b62f-208b-ab83f4046170">UInt64Extension.ThrowIfLessThan(UInt64, UInt64, String, String)</a><br /><a href="cb03dc03-2511-e269-0426-171141159979">UInt64Extension.ThrowIfLessThan(TException)(UInt64, UInt64)</a><br /><a href="be5ae721-0c52-fc51-9a5a-78545639e961">UInt64Extension.ThrowIfLessThan(TException)(UInt64, UInt64, String)</a><br />