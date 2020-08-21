<h1>Multiplicity on Grammar Tokens</h1>
<section>
<h2>Introduction</h2>
	<p>Rules in a grammar consist of a token to the left of a 
	colon, followed by a list of tokens with optional guards applied to them on 
	the right. Sometimes we wish to express that the same token can occur 
	optionally, or a number of times. Typically in parser input syntax this has 
	been done by writing several rules, some of them recursive. For example, if 
	we wanted to write a rule in which the token <code>optToken</code> was optional, we might 
	end up writing a set of rules as follows:</p>
<div class="divSrcCodeBlock"><pre><code>rule: precedingTokens optionalToken followingTokens ;

optionalToken :
    optToken
|
;</code></pre></div>
<p>
	The action functions or inline action code blocks for the three rules would need
	to be structured so that the top rule received back, say, a null object from the
	third (empty) rule, and valid data from the second rule.
</p>
<p>
	Similarly, if we wanted to implement a list of zero to many instances of a token,
	we would write a pair of child rules using recursion to implement the list:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: precedingTokens optionalTokenList followingTokens ;

optionalTokenList :
    optionalTokenList optToken
|
;</code></pre></div>
<p>
	The recursive rule allows reductions to accept a list of zero or more consecutive 
	<code>optToken</code>
	elements. The action functions or inline action code would typically arrange that 
	<code>$$</code> contains
	a list of the resulting values from each of the <code>optToken</code> elements. The list would then arrive
	in the parent rule as a list whose length and content could be interrogated in the parent
	rule's action code.
</p>
<p>
	A similar construct can be used for a list of one to many instances of an element:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: precedingTokens tokenList followingTokens ;

tokenList :
    tokenList optToken
|	optToken
;</code></pre></div>
<p>
	ParseLR grammars have an abbreviated construct that allows optional, optional lists, and
	non-empty lists of tokens to be directly represented in a grammar rule. Internally, the
	parser generator creates instances of the rules as shown above.
</p>
</section>
<section>
<h2>Multiplicity on Tokens</h2>
	<p>To represent differing multiplicity on tokens in a 
	grammar rule, the tokens are followed by a multiplicity symbol. The symbol 
	used is consistent with regular expressions, and with other parsers that 
	have similar capability:</p>
	<table style="width: 50%">
		<tr class="tableHeader">
			<td>SYMBOL USED</td>
			<td>MULTIPLICITY</td>
		</tr>
		<tr>
			<td>'?'</td>
			<td>Optional token (zero or one occurrences)</td>
		</tr>
		<tr>
			<td>'*'</td>
			<td>Optional list of tokens (zero through many 
			occurrences)</td>
		</tr>
		<tr>
			<td>'+'</td>
			<td>Non-empty list of tokens (one through many 
			occurrences)</td>
		</tr>
	</table>
<p>
	For example, if we wanted to write a rule in which the first right hand side token was
	optional, the second was an optional list, and the third a non-empty list, we might
	write the rule in the form:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: first? second* third+ ;</code></pre></div>
</section>
<section>
<h2>Multiplicity Actions</h2>
<p>
	Whenever a token is followed by a multiplicity symbol, the token's <code>$N</code> value as used
	in the action code on rule reduction is of type <code>List&lt;object&gt;</code>. The elements in
	this list are the values from each of the instances of the multiple tokens within the
	sequence. In particular, empty lists still return a <code>List&lt;object&gt;</code>, but with zero
	elements in it. Similarly the single instance in a
	<code>'?'</code> multiplicity is still returned
	as a single element within a list of objects. Your action code should be written
	accordingly.
</p>
<p>
	An example of a rule accessing the individual elements in a list is shown below:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: 
    child*
    {
        <strong>List&lt;object&gt; children = $0 as List&lt;object&gt;;</strong>
        foreach(object o in children)
        	DoSomethingWithString((string)o);
    }
;

child:
    someTokens
    {
    	$$ = SomethingThatGetsAStringFrom($0);
    }
;</code></pre></div>
<p>
	The extraction and casting to actual type of each of the arguments in a 
	<code>List&lt;object&gt;</code> is tedious
	and error prone. There is therefore a generic method provided in the 
	<code>Parsing.Parser</code> and in the <code>Parsing.GeneralisedParser</code> base classes with signature 
	<code>public IList&lt;T&gt; AsList&lt;T&gt;(object 
	arg);</code> that takes
	one of the token values as the parameter to its constructor, and interprets it as an 
	<code>IList&lt;T&gt;</code> for
	you. Since the action code is either written inline in the grammar, or within the source code for a partial
	parser class, the <code>Parsing</code> namespace is typically already included by a 
	<code>using</code> statement at the top of the
	source file. An example of its use is shown below:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: 
    child*
    {
        <strong>IList&lt;string&gt; children = AsList&lt;string&gt;($0);</strong>
        foreach(string s in children)
        	DoSomethingWithString(s);
    }
;

child:
    someTokens
    {
    	$$ = SomethingThatGetsAStringFrom($0);
    }
;</code></pre></div>
<p>
Similarly for optional tokens (those using the '?' as their multiplicity indicator) it is
not intuitive to treat these as a collection using the <code>AsList&lt;T&gt;</code> helper
method. There is an interface in the <code>Parsing</code> namespace called
<code>IOptional&lt;T&gt;</code> that contains the boolean property <code>HasValue</code> and
the generic property <code>T Value</code>. This allows the writer of action code in
grammars to use a helper function <code>AsOptional&lt;T&gt;($N)</code> to return an
instance of this interface. An example of its use appears below:</p>
<div class="divSrcCodeBlock"><pre><code>rule: 
    child?
    {
        <strong>IOptional&lt;string&gt; child = AsOptional&lt;string&gt;($0);</strong>
        if(<strong>child.HasValue</strong>)
        	DoSomethingWithString(<strong>child.Value</strong>);
    }
;

child:
    someTokens
    {
    	$$ = SomethingThatGetsAStringFrom($0);
    }
;</code></pre></div>

</section>
<section>
<h2>Multiplicity and Guard Conditions</h2>
	<p>A distinguishing feature of ParseLR is that each 
	token, terminal or non-terminal, can have a guard condition associated with 
	it when it appears to the right hand side of a grammar rule. In order for 
	the token to be shifted, or for a rule to be reduced, the input token must 
	match and the guard condition evaluated at that point in time must be true. 
	Guard conditions can be used in conjunction with multiplicity symbols too.</p>
	<p>What is interesting is that the multiplicity can be 
	associated with one of <em>two</em> guard conditions. In a rule element with 
	multiplicity applied, such as <code>token*</code> for example, a guard 
	condition might need to be evaluated for each successive instance of <code>
	token</code>. A guard condition might also be needed that applies to the 
	whole list once all its components have been recognised, and could even be 
	the guard condition that determines when the list is finished. To capture 
	this, guard conditions may be placed before and/or after the multiplicity 
	symbol. Consider the following example:</p>
<div class="divSrcCodeBlock"><pre><code>rule: 
    rule : earlierTokens <strong>token[GuardOnEach]*[GuardOnWholeList]</strong> laterTokens ;</code></pre></div>
<p>
	In this rule, <code>GuardOnEach</code> is tested for each instance of <code>token</code> for it to be
	recognised. <code>GuardOnWholeList</code> must be true for the end of the list. In
	practice, the parser generator expands this rule internally as follows:
</p>
<div class="divSrcCodeBlock"><pre><code>rule: 
    rule : earlierTokens zeroToMany_token_GuardOnEach[GuardOnWholeList] laterTokens ;
    zeroToMany_token_GuardOnEach : zeroToMany_token_GuardOnEach token[GuardOnEach]
    |
    ;</code></pre></div>
<p>
	Similar expansions handle the multiplicities '+' and '?'.
</p>
</section>
