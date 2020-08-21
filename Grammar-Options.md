<h1>Options section of grammar file</h1>
<p>This section is used to list various settable options used by the parser generator. When generating the source code for the parser 
from the grammar input, these 
options are used to configure parts of the source code.</p>
<p>The list of options contained between the opening and closing curly braces of 
the <code>options </code>section can be in one of two formats. Either each 
option is just a keyword whose presence causes a 
corresponding flag to be set to true, or 
is a keyword followed by an 
identifier string. Options are separated from each other by commas, meaning that 
no comma is required after the last option in the list. At present, the 
following table lists all the options that have been implemented.</p>
<p>At present there are three possible options that can be set in the options 
section:</p>
<div><table>
	<tr class="tableHeader">
		<td>OPTION</td>
		<td>DEFAULT</td>
		<td>DESCRIPTION</td>
	</tr>
	<tr>
		<td><code>assemblyref dllName</code></td>
		<td>(No default)</td>
		<td>This option is equivalent to adding a reference to an external assembly
		if the types in that assembly are needed by the inline source code
		in the grammar file. This option is only permitted in grammars that
		are being parsed for use in an inline parser. If this option appears
		in a grammar that is compiled with ParseLR.exe, it will cause an
		error message to be displayed, and no output source code will
		be generated. The alternative option <code>reference</code> is an alias 
		for <code>assemblyref</code>.</td>
	</tr>
	<tr>
		<td><code>using nameSpaceName</code></td>
		<td>(No default)</td>
		<td>This option adds a <code>using </code>statement to the top of the generated 
		source file when creating the source code for an off-line parser. Its 
		purpose is to allow the action code embedded in the off-line version of 
		the grammar rules to gain access to .NET libraries or project DLLs 
		without having to spell out full namespaces on library members. This 
		option can appear multiple times, thereby permitting multiple <code>
		using </code>statements to be added to the source code. Note that there 
		is a default list of namespaces for which <code>using </code>statements 
		are added to the source code anyway. The list includes: <code>System</code>,
		<code>System.Linq</code>, <code>System.Text</code>, <code>System.IO</code>, 
		and <code>System.Collections.Generic</code>. If you provide no <code>
		using</code> statements in the options section, these are automatically 
		added. If you provide any <code>using</code> statements, this automatic 
		addition is disabled and you will have to provide <code>using</code> 
		statements for each library namespace your FSM code will need.</td>
	</tr>
	<tr>
		<td><code>namespace nameSpaceName</code></td>
		<td><code>Parsing</code></td>
		<td>This sets the namespace for the output source code when creating an 
		off-line parser. The value should match the namespace within which the 
		parser class will be compiled along with its other application-specific 
		classes.</td>
	</tr>
	<tr>
		<td><code>parserclass className</code></td>
		<td><code>LRParser</code></td>
		<td>This sets the name of the parser class in the source code. It should 
		obviously match the parser class name you have chosen in your 
		non-auto-generated part of the parser class.</td>
	</tr>
</table></div>

<h2>Example</h2>
<div class="divSrcCodeBlock"><pre><code>
options
{
    assemblyref SomeAssembly.dll, // An externally referenced assembly
    using System.Reflection,      // Clearly our application uses the reflection APIs
    using System.Xml,             // An example of a second using statement
    namespace MyApplication,      // Set the enclosing namespace for the application
    parserclass MyParser          // Note the absence of a trailing comma
}
</code></pre></div>

