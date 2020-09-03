<h2>Sample: An English Sentence Parser</h2>
<p>This example implements a simple English sentence parser. The user types in a 
simple sentence in English, using words from a very tiny vocabulary, then clicks 
the Parse button. The parser reads the sentence, and identifies the sentence 
structure. It then reports on the number of adjectives in the sentence, 
whether it was in the present or past tense, and whether the subject of the 
sentence was singular or plural. The rules for sentence construction are very 
simple. The sentence can begin with an optional adverb. The subject can be 
preceded by the definite or indefinite article if singular, and can be decorated 
by zero or more adjectives. The verb can be preceded by an adverb, and is either 
present tense, or the past (perfect) tense. The object of the sentence can be 
preceded by the definite or indefinite article<span lang="en-gb"> ("the" or "a")</span>, and can be decorated by zero or 
more adjectives. Finally<span lang="en-gb">,</span> an optional adverb can appear
<span lang="en-gb">to the left of the verb</span>.</p>
<p>The vocabulary is also extremely limited in this demonstration, with words 
taken from the following sets:</p>
<table align="center" style="width: 40em">
	<tr>
		<td><strong>Nouns</strong></td>
		<td><strong>Verbs</strong></td>
		<td><strong>Adjectives</strong></td>
		<td><strong>Adverbs</strong></td>
	</tr>
	<tr>
		<td>Cat</td>
		<td>Lick</td>
		<td>Hairy</td>
		<td>Noisily</td>
	</tr>
	<tr>
		<td>Dog</td>
		<td>Defend</td>
		<td>Pink</td>
		<td>Morosely</td>
	</tr>
	<tr>
		<td>Rabbit</td>
		<td>Like</td>
		<td>Little</td>
		<td>Lovingly</td>
	</tr>
	<tr>
		<td>Human</td>
		<td>Reveal</td>
		<td>Cold</td>
		<td>Quickly</td>
	</tr>
</table>
<p>An example of a valid (grammar 
conformant) sentence could be: "The hairy dogs lovingly licked the little pink rabbit."</p>
<p>This sample demonstrates the use of an inline parser, with the grammar being 
read from a data file <code>SentenceParser.g</code> at run-time. The parser is 
built by calling the parser library method <code>
ParserFactory&lt;SentenceParser&gt;.CreateInstance()</code>, 
after initialising the parser factory using the <code>InitializeFromGrammar</code>
method. This method reads the input grammar at runtime, 
and converts it into a loaded dynamic assembly for the parser defined by the 
grammar.</p>
<p>The sample also demonstrates 
the use of guard functions on input tokens within the grammar. These are used to 
make sure that a plural verb matches a plural subject, in this example.</p>
<p>The structure of the parser tables that drive the parser state machine can be 
viewed by clicking the Parser Tables button. This is interesting as it 
demonstrates how the parser generator algorithm rewrites the grammar rules to 
deal with guard conditions on non-terminal tokens in the grammar.</p>
<p>The other thing of note in this example is that it shows how to bind rule
reduction actions to named methods in the <code>SentenceParser</code> class, as well as
how to write and use inline action code in the grammar itself. Mixing these two
approaches is probably undesirable, but for the purposes of demonstrating
both techniques in one example it has been done here.</p>
<p>The source code and grammar files for the projects in this 
example will be found in the <code>SentenceParserExample</code> folder.</p>