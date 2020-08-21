<h1>Individual grammar rules</h1>
<p>The <code>grammar</code> section of a grammar description consists of a list of grammar 
rules. Each grammar rule defines what sequence of input symbols would have to be 
recognised before a particular rule construct has been recognised. For example, 
a rule construct that describes a real number might be defined as an optional 
plus or minus sign, followed by zero or more digits, followed by an optional 
period and subsequent arbitrary number of digits. A grammar rule is a formal way 
of writing down such a rule construct.</p>
<p>To understand how a rule is written down we need to define the two terms: <em>
terminal token</em> and <em>non-terminal token</em>.</p>
<p>A <em>terminal token </em>is one of the tokens returned by the input 
tokeniser. A terminal token has a token type and optionally an associated value. 
The list of token types the input tokeniser can generate is given in the <code>
tokens</code> or <code>events</code> section of the input grammar description. 
The input tokeniser's job is to recognise the real input stream of events or 
symbols and to transform them into a stream of tokens that are defined as being 
recognised in the grammar description. For example, an input tokeniser that 
reads characters from an input file might transform individual characters in the 
range '0' to '9' into a token of type <code>DIGIT</code> where the associated 
value is the numeric value 0 to 9 corresponding to the character received. It 
will be the token type <code>DIGIT</code> that will be recognised within a 
grammar rule.</p>
<p>A <em>non-terminal token</em> is an identifier used as an abbreviation for a 
sequence of other tokens that has been recognised, be they terminal or non-terminal or a combination of 
the two. In practice, every non-terminal used within a grammar description 
appears as the left hand side of at least one of the grammar rules. That rule 
defines what sequence of tokens has to be recognised on the input stream before 
that non-terminal token has been observed.</p>
<p>As an example, we shall consider the real number rule described above. 
Written using the grammar rule syntax, assuming <code>SIGN</code>, <code>PERIOD</code> and 
<code>DIGIT</code> are 
terminal token types, the following group of rules describe valid real numbers:</p>
<div class="divSrcCodeBlock"><pre><code>
realNumber: optSign digits optFractionalPart ;

optSign: SIGN ;
optSign: ;

digits: digits DIGIT ;
digits: DIGIT ;

optFractionalPart: PERIOD digits ;
optFractionalPart: ;       
</code></pre></div>
<p>Notice the basic syntax for a grammar rule. A single non-terminal token 
that is being defined appears to the left of a colon character. After the colon 
appear zero or more terminal or non-terminal tokens. The whole grammar rule is 
terminated by a semi-colon. The top rule of the grammar above says that a <code>
realNumber</code> has only been recognised on the input stream when an <code>
optSign</code> has been recognised, immediately followed by a <code>digits</code> 
non-terminal, followed by an <code>optFractionalPart</code>.</p>
<p>Notice too that the grammar nests rules. In order for a <code>realNumber</code> 
to be recognised, one of its input tokens must have been a <code>digits</code> 
token. In order for the <code>digits</code> token to have been recognised 
though, a sequence of one or more contiguous <code>DIGIT</code> terminal tokens 
must have been received, as defined by the two rules with <code>digits</code> to 
the left of their colon.</p>
<p>The grammar rules may be recursive. One rule in the above list states that in 
order for a <code>digits</code> token to have been seen on the input stream, a
<code>digits</code> token followed by a single <code>DIGIT</code> terminal token 
must have been seen.&nbsp; This rule looks like it might never be recognised 
completely in the input stream, as in order to complete itself, it must have 
already seen a complete version of itself followed by a <code>DIGIT</code>. 
However, there is a second rule that also identifies a second circumstance in 
which we can say we have recognised a <code>digits</code> token, namely a single
<code>DIGIT</code> non-terminal token.</p>
<p>Assume that we have a two-digit input sequence for example. The first digit 
character causes the input tokeniser to return a <code>DIGIT</code> token to the 
grammar parsing engine. The engine knows that it has a rule saying receipt of a 
single <code>DIGIT</code> can be recognised as a <code>digits</code> 
non-terminal, so it converts (<em>reduces</em>) its record of an input <code>
DIGIT</code> into a received <code>digits</code> token. The second digit 
character to be read from the input tokeniser causes the parsing engine to 
recognise that its previously recorded <code>digits</code> token followed by a
<code>DIGIT</code> terminal token is the right hand side of the other <code>
digits</code> grammar rule, and so it replaces both recorded tokens with the 
single recognised <code>digits</code> token. Hence the two <code>digits</code> 
rules define the fact that an arbitrary length sequence of one or more digit 
characters reduces to a single recognised <code>digits</code> token. As implied 
in this section, replacing a sequence of terminals and non-terminals that have 
been recognised as matching the right side of a rule with the single 
non-terminal token that appears at the left side of the rule is known as <em>
reducing</em> by that rule.</p>
<p>Notice that some rules have no tokens between the colon and the terminating 
semi-colon. This means that that rule has been recognised when no further input 
tokens have been received at that point in the grammar. These empty rules are 
applied only if the non-empty rules don't apply. Hence in the grammar above, an
<code>optSign</code> has been recognised if a <code>SIGN</code> (a '+' or a '-') 
is seen, but if the next input token is neither a '+' or a '-', we just assume 
we've recognised an <code>optSign</code> anyway. This allows the <code>optSign</code> 
in the top rule (the rule defining <code>realNumber</code>) to be recognised 
even if there is no sign character before the digit sequence.</p>
<p>A common abbreviation of the grammar allows us to group all the rules that 
share the same left hand token, and to only write the left token name once. We 
separate the several rules that all reduce to the same non-terminal using the 
'or' operator, which is the same vertical bar character used for bitwise-or in 
the C family of languages. Hence the grammar rules 
above would more commonly be written as:</p>
<div class="divSrcCodeBlock"><pre><code>
realNumber:
    optSign digits optFractionalPart 
;

optSign: 
    SIGN 
|   // This rule is empty
;

digits: 
    digits DIGIT
|   DIGIT
;

optFractionalPart: 
    PERIOD digits
|
;     
</code></pre>
</div>
<p>
Note that the layout used here is not required, as white space and newlines are
merely separators. It is however a common layout so that the separate rules and
rule groups are easily identified. Note too that the comment begun with two
forward slash characters is not required for empty rules, but is included above
to highlight an example of an empty rule.
</p>

