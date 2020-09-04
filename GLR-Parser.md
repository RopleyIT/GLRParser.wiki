<h1>The GeneralisedParser class</h1>
<section>
<h2>Differences between LR(1) and GLR parsers</h2>
<p>The parser tables used by LR(1) and GLR parsers are the same, except 
for two small differences. First, when constructing a set of parser tables for 
an LR(1) parser, the parser generator tries to identify places where 
shift-reduce and reduce-reduce conflicts occur, and will fail to produce a 
set of parser tables (and hence a parser) if these conflicts are encountered. 
This is not the case when constructing a GLR parser, as the GLR parsing 
algorithm merely clones the parser stacks when a conflict is encountered.</p>
<p>Second, there is a property in the <code>IParser</code> interface (implemented by both the 
<code>Parser</code> class and the <code>GeneralisedParser</code> class) called 
<code>ParserType</code>. This readonly 
string property is set to <code>"LR1"</code> for a regular lookahead parser, and to 
<code>"GLR"</code> for 
a generalised parser.</p></section>
<section>
<h2>Writing offline GLR parsers</h2><p>
Using ParseLR to create source code for an offline GLR parser is virtually the same as
for an LR(1) parser, which is described <a href="Writing-Offline-Parser-Classes">elsewhere</a>.
The primary difference is that the application-specific parser class should have <code>GeneralisedParser</code> as
its base class rather than <code>Parser</code>. Since these two base classes both implement the
	<code>IParser</code> interface, and the methods and properties of that interface are all you need to
use from your parser, there is very little you have to do when writing your parser class.</p>
<p>The only thing you will need to be aware of is that you may have to write <a href="GLR-Merging">merge action
functions</a> to resolve those places in the grammar where two separate valid parses merge
on a reduction to the same non-terminal. You can find out how to write these merge
functions <a href="GLR-Merge-Functions">here</a>.</p>
</section>
<section><h2>Writing inline GLR parsers</h2>
<p>Writing inline GLR parsers similarly is very much like <a href="Writing-Inline-Parser-Classes">writing inline LR(1) parser classes</a>.
The main difference is that you must derive your application-specific parser class from
the <code>GeneralisedParser</code> base class rather than the <code>Parser</code> base class. In addition, when you use the parser factory's <code>ParserFactory&lt;MyParser&gt;.InitializeFromGrammar</code> method, you must make sure the <code>generalisedParser</code> parameter is set to <code>true</code>. This will automatically
ensure that the right kind of parser is created and used at runtime to handle the input token
or event streams, and will turn off shift-reduce and reduce-reduce conflict rejection
when building the parser tables. The <code>ParserFactory&lt;MyParser&gt;.CreateInstance()</code> method is
then used to create each instance of a generalised parser.
</section>
<section><h2>Running a GLR parser</h2>
<p>When a GLR parser is run on a sequence of input tokens or events, its behaviour is slightly different
to the behaviour of an LR(1) parser. As it is designed to capture every valid parse of an ambiguous grammar,
at the end of parsing you will be left with an array of parse trees, each element of which represents
a valid interpretation of the input token sequence. These parse trees are found in a property of the <code>GeneralisedParser</code>
class whose declaration looks like: <code>IToken[] ParserResults;</code> where each <code>IToken</code> is
actually an instance of the <code>NonterminalToken</code> class, and is the root of a different valid parse tree.
To understand how this tree is constructed beneath a <code>NonterminalToken</code> object, <a href="GLR-Actions">visit this page</a>.</p>
<p>A second behavioural difference relates to the action code executed when each grammar rule is recognised
and reduced. Action code is no longer executed as soon as a rule is reduced, because there may be
other parse trees being composed at the same time, for which different rules might be recognised, and we don't yet know
which of these parses is the true one. Instead,
the blocks of action code are executed in exactly the same order as they would have been in an LR(1) parser, but
only when you retrieve the value of the <code>ParserResults[N].Value</code> property after the parse
is over.</p>
<p>Lastly, note that a GLR parser is often used with <a href="GLR-Merging">merge action
functions</a> to resolve those places in the grammar where two separate valid parses merge
on a reduction to the same non-terminal. The intention of these functions is to help the parser when there is
ambiguity in the input grammar, by telling the parser which of the two interpretations to drop and which to keep.
Hence, in many cases, the <code>ParserResults</code> array property in the <code>GLRParser</code> class
should end up with a length of one, and the only valid resulting parse tree should be the one in
<code>ParserResults[0]</code>.</p>
</section>