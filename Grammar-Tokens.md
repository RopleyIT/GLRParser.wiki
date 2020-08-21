<h1>The list of tokens or input events</h1>
<p>The <code>tokens </code>or <code>events </code>section (the names are 
synonyms) contains a definitive list of the recognised input tokens that the 
parser consumes. This is the alphabet of tokens that the input tokeniser object 
must provide. Arrival of any other value than those in this list will cause the 
parser to report an error. Although the two keywords have exactly the same 
effect, in practice you might use the word <code>tokens</code> when constructing 
a traditional parser that reads input tokens from a tokeniser, but might use the 
keyword <code>events</code> when using the grammar to describe a state machine. 
In this latter case the tokeniser is really the class that provides the input 
stream of input events that the state machine responds to.</p>
<p>Each token has a name and a value, however the value can be left out if you 
are happy for the parser generator to provide a value automatically. If 
providing a value of your own, it must be an integer value between zero and 
16383 inclusive. The auto-generated token values lie outside this range, so it 
is possible to mix defined and auto-generated token values within the same 
grammar.</p>
<p>Once the parser has been created from your grammar, it is possible for your 
tokeniser to look up the values that have been assigned to each token name. 
Parser generation creates a dictionary-like property in the parser factory
whose name is <code>Tokens</code>. If you want to look up the value 
that was allocated to the token with name <code>SQUIGGLE</code>, and your parser class is 
named <code>MyParser</code>, the following code will obtain the token value:</p>
<div class="divSrcCodeBlock"><pre><code>
int squiggleTokenValue = ParserFactory&lt;MyParser&gt;.Tokens["SQUIGGLE"];
</code></pre></div>
<p>Note that the above process will be quite inefficient if called to look up 
token values repeatedly while scanning input. It might be better to look these up 
and cache them into named readonly integers, or perhaps assign values to the 
tokens in the grammar that match those in the tokeniser.</p>
<p>Entries in the tokens section of the grammar are separated by commas. There 
is no comma between the final entry and the closing curly brace. Each entry 
consists of the token name, and optionally an equals sign followed by an integer 
numeric value.</p>
<h2>Example</h2>
<div class="divSrcCodeBlock"><pre><code>
tokens
{
	INTEGER = 1,     // Has a user-specified token value
	IDENTIFIER = 2,  // Also has a user=specified value
	PLUS,            // Will be allocated a value beyond 16384
	MINUS,
	TIMES,
	DIVIDE,
	LPAREN,
	RPAREN
}
</code></pre></div>

<p>Note that there are some reserved token names used internally by the parser generator, 
which you should not use. These are currently: <code>EOF</code>, <code>SOF</code>,
<code>ERR</code>, and <code>_Start</code>.</p>

