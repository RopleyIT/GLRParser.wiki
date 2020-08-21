<h1>Guards/Conditions section of grammar</h1>
<p>The guards or conditions section of the grammar input file is optional. It is 
denoted by either the keyword <code>guards</code> or <code>conditions</code> 
followed by the comma-separated list of guard function names enclosed in curly 
braces. The parselr parser extends the more traditional model of a parser 
generator by supporting guard conditions that must be true at the time an input 
event or token arrives. This has little or no meaning for traditional parsers, 
but when the grammar is describing a state machine, the transitions between 
states are caused by events that can be accompanied by a guard condition. Only 
if the event occurs and the guard condition is true will the transition be made.</p>
<p>Guard conditions can be placed on both tokens and on non-terminal symbols in 
the grammar. When placed on a non-terminal symbol, the interpretation is that 
the guard condition is being imposed on the last terminal token within the 
non-terminal rule expansions. This is explained in more detail elsewhere.</p>
<p>For in-line parsers, note that every guard condition listed in the <code>guards</code> section 
must have corresponding guard testing code within the parser class.&nbsp; This 
can either be written between curly braces after the guard name in the grammar, 
or can be a guard function written into the parser class that accompanies the 
parser.&nbsp; If your grammar's <code>options</code> section had 
the <code>namespace</code> set to <code>MyApplication</code> and the <code>
parserclass</code> to <code>MyParser</code>, this means you have to write a 
guard function with the correct signature and name within the class <code>
MyApplication.MyParser</code>.</p>
<p>Each guard function must be public, must return a boolean, and takes an 
argument of type <code>object</code>. In other words, it type-matches the <code>
Func&lt;object, bool&gt;</code> delegate. The argument equals the <code>Value</code> 
property from the input token that is being processed at the time the guard 
condition is being evaluated. It is assumed that the programmer 
writing the guard function will know the true type of the argument passed to it. Hence 
the correct cast can be applied to the <code>object</code> argument to gain access to the parameter if it is needed.</p>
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
    public partial class MyParser
    {
        ... other things ...
        
        <strong>public bool IsFriendly(object tokenValue)
        {
            return !(tokenValue as Animal).EatsHumans();
        }</strong>
        
        ... the other three guard methods ...
    }
}
</code></pre></div>
<h2>Guards written inline</h2>
<p>
As mentioned above, you also have the option of writing the guard
function code embedded in the grammar description. To do this, a number of points
should be noted:
</p>
<ul>
<li>The code for the body of each guard method should immediately follow the name
of the guard function in the <code>guards</code> or <code>conditions</code> section;</li>
<li>The code for the body of each guard method should be enclosed in curly braces;</li>
<li>The single object argument to the guard function, which contains the value from
the input token the guard is being applied to, is represented by the special
identifier <code>$token</code>;</li>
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
        return !($token as Animal).EatsHumans();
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
