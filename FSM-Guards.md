<h1>Guards/Conditions section of FSM specification</h1>
<p>The guards or conditions section of the FSM input grammar is optional. It is 
identified by either the keyword <code>guards</code> or <code>conditions</code> 
followed by the comma-separated list of guard function names enclosed in curly 
braces. When the input description is describing a state machine, the transitions between 
states are caused by events that can be accompanied by a guard condition. Only 
if the event occurs and the guard condition is true will the transition be made.</p>
<p>Guard conditions can be placed on events in 
the input grammar, by placing the guard condition in square brackets. For in-line 
state machines, note that every guard condition listed in the <code>guards</code> section 
must have a corresponding guard testing function within the part of the parser 
class that you will write.&nbsp; For offline state machines, you may provide guard 
functions in this way too, if you wish. However it is also possible to write the 
guard function code into the grammar description if your state machine will be built 
offline from auto-generated source code. This is discussed later in this page. If your grammar's <code>options</code> section had 
the <code>namespace</code> set to <code>MyApplication</code> and the <code>
fsmclass</code> to <code>MyFSM</code>, this means you have to write a 
method with the correct guard function signature and name within the class <code>
MyApplication.MyFSM</code>.</p>
<p>Each guard functon must be public, must return a boolean, and must take no 
arguments. Any variables that the guard function needs access to in order to 
determine wheter to return <code>false</code> or <code>true</code> must be 
accessible from the context of the FSM class within which the guard function is 
written.</p>
<h2>Example</h2>
<p>An example of a guards section containing the names of four guard-evaluating 
methods from your parser:</p>
<div class="divSrcCodeBlock"><pre><code>
guards
{
    IsFriendly,
    EatsHumans,
    Asleep,
    Alive
}
</code></pre></div>

<p>An example of the parser class that provides these four method 
implementations:</p>
<div class="divSrcCodeBlock"><pre><code>
namespace MyApplication
{
    public partial class MyFSM
    {
        ... other things ...
        
        <strong>public bool IsFriendly()
        {
            return !someAnimalOfInterest.EatsHumans();
        }</strong>
        
        ... the other three guard methods ...
    }
}
</code></pre></div>
<h2>Guards in offline parser grammars</h2>
<p>
When your grammar is going to be converted into source code for a state machine using the 
<code>ParseLR.exe</code> application, you also have the option of writing the guard
function code embedded in the grammar description. To do this, a number of points
should be noted:
</p>
<ul>
<li>The code for the body of each guard method should immediately follow the name
of the guard function in the <code>guards</code> or <code>conditions</code> section;</li>
<li>The code for the body of each guard method should be enclosed in curly braces;</li>
	<li>The context within which the code is written is the context of the FSM 
	class itself, meaning that the code has access to private members of the FSM 
	class if needed;</li>
	<li>The code block should return a boolean result for all possible paths through
the code block.</li>
</ul>
<p>Here is an example showing the <code>IsFriendly</code> guard function from
the example above, rewritten as an inline guard function. The remaining three 
guard functions are written manually into the parser class in the way described 
above:</p>
<div class="divSrcCodeBlock"><pre><code>
guards
{
    IsFriendly
    <strong>{
        return !someAnimalOfInterest.EatsHumans();
    }</strong>,
    EatsHumans,
    Asleep,
    Alive
}
</code></pre></div>
<p>
Interestingly this guard function makes a call on one
of the other guards as part of its guard logic. Another
way this might have been done would have been to apply
the logical not operator where the guard condition is applied
to a token in the grammar, i.e. to use <code>[!EatsHumans]</code>
rather than <code>IsFriendly</code>.
</p>
