<h1>Parsing guard expressions in LR(1) grammars</h1>
<p>In this document, we explain how the parser transforms a grammar containing
non-terminals that have guard conditions applied into a grammar where guards
only appear on terminal tokens in rules. This enables parsers with a simple
extension to support guarded terminal tokens to handle the more complex
grammars that allow guards on non-terminal tokens.</p>
<h2>Guards on terminal symbols</h2>
<p>When appying a guard expression to a terminal token in a grammar rule, this 
is interpreted as meaning that the specified terminal token must be seen in the 
input stream, and the guard must evaluate to true once the token has been seen, 
before the rule can shift to the next token, or reduce to the parent rule if the 
guard is applied to the last token in the rule. Applying guards to terminal 
tokens in an LR grammar is a simple but useful extension to the parsing engine.</p>
<h2>Rewriting grammars with guards on non-terminal symbols</h2>
<p>A guard condition on a non-terminal symbol in a rule production implies that 
the guard condition should be applied to the last terminal token within each 
expansion of that non-terminal. Hence a new set of productions should be added 
for the non-terminal with that condition applied. The rules for generating a 
grammar containing these expansions are described below.</p>
<p>We are going to show 
the transformations that are applied using the following sample input grammar. 
In this grammar, lower-case identifiers represent non-terminal tokens, while 
upper-case identifiers are terminal tokens as received from the input tokeniser. 
Note that the top-level 
non-terminal token that will have been recognised if the input token 
sequence obeys that grammar is <code>topRule</code>. Note also that there are
two places where a guard condition is applied to a non-terminal token, both of
them being the application of the guard condition <code>[C1]</code> to the
non-terminal token <code>z</code>.</p>
<p>The numbered alpha symbols in curly
braces represent the places in the grammar where an action is executed in
response to a production being recognised, immediately prior to its
reduction. Our aim is to show that the actions still get executed at the
correct time and in the correct order, despite the transformations to
the grammar:</p>
<div class="divSrcCodeBlock"><pre><code>
topRule: // The original top-level rule
   Z w {α0}
|  w {α1};

w: x y z[C1] V {α2}
|  x y z[C1] x {α3};

y: Y Y {α4}
|  ε {α5};

z: Z y {α6}
|  y W {α7}
|  ε {α8};

x: X Y {α9}
|  ε {α10};
</code></pre></div>
<p>
The first transformation ensures you 
start with an expanded top-level grammar rule, as required by LR parsers. This 
guarantees that the entry rule never appears on the right hand side of an 
expansion. Note that the expanded grammar rule, called <code>_start</code> in 
the code sample below, now includes a synthetic first 
terminal token (<code>SOF</code>) before the top rule. This is because the algorithm used to 
recognise guards on non-terminals recursively applies the guard condition to 
tokens on the non-terminal’s left, if the non terminal includes the empty 
expansion among its productions. Thus in the extreme case of an empty grammar 
being a valid completion of the grammar, we have a token to which we can attach 
a guard condition that has moved left through the grammar right up to the parent 
rule. The grammar is rewritten below:</p>
<div class="divSrcCodeBlock"><pre><code>
_start: SOF topRule; // Auto-expanded rule

topRule: // The original top-level rule
   Z w{α0}
|  w {α1};

w: x y z[C1] V {α2}
|  x y z[C1] x {α3};

y: Y Y {α4}
|  ε {α5};

z: Z y {α6}
|  y W {α7}
|  ε {α8};

x: X Y {α9}
|  ε {α10};
</code></pre></div>
<p>Next, for each non-terminal with a guard condition, add a new set of productions
for that non-terminal guard pair as the LHS of the production. The RHS will
have its last token modified to take the same guard condition.</p>
<div class="divSrcCodeBlock"><pre><code>
_start: SOF topRule;

topRule:
   Z w{α0}
|  w {α1};

w: x y z[C1] V {α2}
|  x y z[C1] x {α3};

y: Y Y {α4}
|  {α5};

z: Z y {α6}
|  y W {α7}
|  {α8};

x: X Y {α9}
|  {α10};

z<sub>C1</sub>:
   Z y[C1] {α6}
|  y W[C1] {α7}
|  [C1] {α8};
</code></pre></div>
<p>Apply this rule recursively for any further non-terminals
that the guard condition gets moved to in the expansion:</p>
<div class="divSrcCodeBlock"><pre><code>
y<sub>C1</sub>:
   Y Y[C1] {α4}
|  [C1] {α5};
</code></pre></div>
<p>
Now we notice that for some of the productions in the examples given above, some of the expansions result in a guard condition at the 
beginning of the rule, rather than on a terminal or non-terminal 
symbol in the rule. These are what we shall term <em>carry-back</em> guard 
conditions. For convenience in later expansions, we shall divide 
these rules into two sets, the set consisting of an embedded guard 
condition but with no guard at the beginning of the rule (denoted 
using subscript φ), and a set beginning with the guard condition 
(denoted using subscript ε) as follows:
</p>
<div class="divSrcCodeBlock"><pre><code>
z<sub>φC1</sub>: Z y[C1] {α6}
|    y W[C1] {α7};

z<sub>εC1</sub>: [C1] {α8};

y<sub>φC1</sub>: Y Y[C1] {α4};

y<sub>εC1</sub>: [C1] {α5};
</code></pre></div>
<p>
The carry-back guards now have to be applied to the rules in which 
the guarded non-terminals appear. Any place in a rule where we see 
<code>p: q r[C] s</code>, and <code>r[C]</code> has a carry-back set of rules, we shall replace 
it with two rules. One rule merely replaces <code>r[C]</code> with <code>r<sub>φC</sub></code>,
while the other rule in which we carry back the condition to the previous symbol 
replaces <code>r[C]</code> with its empty set rule: <code>p: q[C] r<sub>εC</sub> s</code>. 
In our grammar, this means we shall replace rules as follows:</p>
<div class="divSrcCodeBlock"><pre><code>
w: x y z<sub>φC1</sub> V {α2}
|  x y z<sub>φC1</sub> x {α3}
|  x y[C1] z<sub>εC1</sub> V {α2}
|  x y[C1] z<sub>εC1</sub> x {α3};
</code></pre></div>
<p>
We also have a similar modification to apply in one of our previously added rules:
</p>
<div class="divSrcCodeBlock"><pre><code>
z<sub>φC1</sub>: Z y<sub>φC1</sub> {α6}
|    Z[C1] y<sub>εC1</sub> {α6};
</code></pre></div>
<p>
The newly written rules for <code>w</code> have uncovered some more non-terminals followed by 
guard conditions (<code>y[C1]</code>), so we apply the same rule replacement steps in 
<code>w</code> again, but for <code>y[C1]</code>:
</p>
<div class="divSrcCodeBlock"><pre><code>
w: x y<sub>φC1</sub> z<sub>εC1</sub> V {α2}
|  x[C1] y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  x y<sub>φC1</sub> z<sub>εC1</sub> x {α3}
|  x[C1] y<sub>εC1</sub> z<sub>εC1</sub> x {α3};</code></pre></div>
<p>
We now notice that the non-terminal and guard <code>x[C1]</code> has not been expanded yet, 
so we need to apply that expansion:
</p>
<div class="divSrcCodeBlock"><pre><code>
x<sub>φC1</sub>: X Y[C1] {α9};

x<sub>εC1</sub>: [C1] {α10};
</code></pre></div>
<p>
Causing the rules for <code>w</code> to be remodelled as:
</p>
<div class="divSrcCodeBlock"><pre><code>
w: x y z<sub>φC1</sub> V {α2}
|  x y z<sub>φC1</sub> x {α3}
|  x y<sub>φC1</sub> z<sub>εC1</sub> V {α2}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  [C1] x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  x y<sub>φC1</sub> z<sub>εC1</sub> x {α3}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> x {α3}
|  [C1] x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub>;
</code></pre></div>
<p>
As we now have caused carry-backs for w, so must we split the rules into two groups:
</p>
<div class="divSrcCodeBlock"><pre><code>
w<sub>φ</sub>: x y z<sub>φC1</sub> V {α2}
|  x y z<sub>φC1</sub> x {α3}
|  x y<sub>φC1</sub> z<sub>εC1</sub> V {α2}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  x y<sub>φC1</sub> z<sub>εC1</sub> x {α3}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> x {α3};

w<sub>εC1</sub>:
   [C1] x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  [C1] x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub>;
</code></pre></div>
<p>
As <code>w</code> has now been split into two sets of rules, one with a guard
condition to be carried back, we next recursively apply carry-back rule rewrites 
on all rules in the grammar containing w among the tokens on the right hand side of
any production:</p>
<div class="divSrcCodeBlock"><pre><code>
topRule: Z w<sub>φ</sub> {α0}
| w<sub>φ</sub> {α1}
| Z[C1] w<sub>εC1</sub> {α0}
| [C1] w<sub>εC1</sub> {α1};
</code></pre></div>
<p>Once again, we now see that <code>topRule</code> has its own carry-back rule,
so we split it into two groups:</p>
<div class="divSrcCodeBlock"><pre><code>
topRule<sub>φ</sub>: Z w<sub>φ</sub>{α0}
| w<sub>φ</sub> {α1};
| Z[C1] w<sub>εC1</sub> {α0};

topRule<sub>εC1</sub>: [C1] w<sub>εC1</sub> {α1};
</code></pre></div>
<p>
Since this uncovers a carry back for <code>topRule</code> 
that must be applied to rules containing 
<code>topRule</code> in the RHS expansion, we rewrite 
any rules in which <code>topRule</code> appears on the RHS:</p>
<div class="divSrcCodeBlock"><pre><code>
_start: SOF topRule<sub>φ</sub>
| SOF[C1] topRule<sub>εC1</sub>; 
</code></pre></div>
<p>
Notice that by rewriting the extended starting rule to have a synthetic 
terminal first token that precedes any real tokens in the input stream, we guarantee 
that the starting token <code>_start</code> will never have a carry-back token of its own. 
Hence the start of the grammar applies any carry-back for the entire grammar 
onto the synthetic token. Notice too that at this point, no part of the 
grammar contains a guard condition applied to a non-terminal. Guard 
conditions are always applied to preceding terminal tokens. The fully 
reconstructed grammar is:
</p>
<div class="divSrcCodeBlock"><pre><code>
_start:
   SOF topRule<sub>φ</sub>
|  SOF[C1] topRule<sub>εC1</sub>;

topRule<sub>φ</sub>:
   Z w<sub>φ </sub>{α0}
|  w<sub>φ</sub> {α1}
|  Z[C1] w<sub>εC1 </sub>{α0};

topRule<sub>εC1</sub>:
   w<sub>εC1</sub> {α1}; // Carries back [C1]

w<sub>φ</sub>: x y z<sub>φC1</sub> V {α2}
|  x y z<sub>φC1</sub> x {α3}
|  x y<sub>φC1</sub> z<sub>εC1</sub> V {α2}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2}
|  x y<sub>φC1</sub> z<sub>εC1</sub> x {α3}
|  x<sub>φC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> x {α3};

w<sub>εC1</sub>: x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> V {α2} // Carries back [C1]
|    x<sub>εC1</sub> y<sub>εC1</sub> z<sub>εC1</sub> x {α3}; // Carries back [C1]

x: X Y {α9}
|  {α10};

x<sub>φC1</sub>: X Y[C1] {α9};

x<sub>εC1</sub>: {α10}; // Carries back [C1]

y: Y Y {α4}
|  {α5};

y<sub>φC1</sub>: Y Y[C1] {α4};

y<sub>εC1</sub>: {α5}; // Carries back [C1]

z: Z y {α6}
|  y W {α7}
|  {α8};

z<sub>φC1</sub>: Z y<sub>φC1</sub> {α6}
|    Z[C1] y<sub>εC1</sub> {α6}
|    y W[C1] {α7};

z<sub>εC1</sub>: {α8}; // Carries back [C1]
</code></pre></div>
<p>
This can now be used to construct the first sets and item sets 
for the LR(1) parser in the usual way. A few points to note 
on the implementation of these rules are worth mentioning:</p>
<ul>
<li>
Any epsilon rule (a rule that carries back a guard condition) has 
already had its guard condition mapped back onto the previous token 
in the grammar. Hence when one of these rules is encountered in the 
rewritten grammar, the leading guard condition has already been
mapped back onto any preceding tokens;
</li>
<li>
In a pedantic implementation of this process, every rule group would 
be split into two groups of tokens, being those that have no carry-back 
and those that do. In practice only a subset of the rules will have 
carry-backs into previous elements, and an even smaller group will 
have epsilon rules but no phi rules. The final grammar only needs to 
keep those rules that appear on the RHS of a production, so there may 
be occasions when rules can just be dropped altogether if the pedantic 
approach is taken;
</li>
<li>
The worst case scenario is that the total number of productions doubles 
for the grammar. This naturally implies a bigger cluster of item sets 
for the state machine, and is the price paid for supporting guard 
conditions on non-terminal tokens. The size of the machine can be 
mitigated by using parser table simplifications such as 
LALR(1) or SLR(1) parsing, but this will have the usual 
caveats relating to a reduction in the number of unambiguous grammars 
that can be read. If a combination of LALR(1) parsing with GLR techniques 
is used, this may give the benefits of a reduced size state machine, but at 
cost of running multiple state machines over the same input token sequence 
to see which ones survive the entire input sequence.
</li>
</ul>
<p>
Both the in-line and the offline parser generators used in the ParseLR suite
apply the transformations described above, if they encounter non-terminal
tokens that have guard conditions attached to them. They also perform
canonicalisation of boolean guard conditions to test them for equivalence
against each other as part of the optimisation process. Hence, for example, the expressions
<code>[!X &amp; !Y]</code> and <code>[!(X | Y)]</code> would be treated as
the same guard condition when encountered. 
</p>

