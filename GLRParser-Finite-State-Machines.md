<h1>Finite state machines</h1>
<p>
An LR(1) parser generator is a very sophisticated tool that produces an 
extremely flexible input event pattern recogniser. It does however produce a 
complex state machine that requires a push-down automaton to drive it. For 
simple state machines this is complete overkill.</p>
<p>
Many workflow engines or state machine based controllers just need to have a set 
of states that they can be in at different times, and a set of rules that define 
that when in a 
particular state, if an event of a specified type occurs and an optional guard 
condition is true, we are going to execute some action in response to the event 
and then jump to a new state. The ParseLR toolkit is capable of describing these 
simple finite state machines (FSMs) with a grammar input description, and then 
of translating the input description into source code that will execute that 
state machine. Alternatively it can take the input grammar description at run 
time, and create an executable state machine within the currently running 
program and begin executing it.</p>
<p>
When using ParseLR to create source code for a state machine, the output source 
code is in C#. When using the ParseLR runtime libraries to create an in-process 
state machine at runtime, the inline code embedded in the grammar is in C#, but
the target language used for other parts of the application can be in any .NET language.</p>
<p>This page and the links from it provide documentation for the ParseLR library 
and toolkit when they are being used to create simple finite state machines as 
described above. Alternatively, for details on how to use the toolkit to develop 
LR(1) or GLR canonical parsers, start <a href="/RopleyIT/GLRParser/wiki">here</a>. </p>
<h2>Documentation</h2>
<p>The description of how to write a finite state machine specification for consumption by
the parser generator spans a number of pages. These are best viewed in order as 
follows:</p>
<ul>
	<li>An <a href="FSM-Syntax">overview</a> of the syntax and structure 
	of the FSM description;</li>
	<li>Details of the <a href="FSM-Options">options</a> that can be 
	given at the top of the FSM description;</li>
	<li>The listing of <a href="FSM-Tokens">input event types</a> in the 
	FSM description;</li>
	<li>The listing of <a href="FSM-Guards">guard functions</a> in the 
	FSM description;</li>
	<li>The structure of the <a href="FSM-Section">grammar rules</a> 
	section of the state machine;</li>
	<li>The detail on how to write <a href="FSM-Rules">individual rules</a>;</li>
	<li>Adding <a href="FSM-Guarded-Tokens">guards</a> to events in state 
	machine transitions;</li>
	<li>How <a href="FSM-Errors">errors</a> are handled in state machines;</li>
	<li>Including <a href="FSM-Source-Actions">action source code</a> into 
	rules for state machines;</li>
	<li>How to <a href="Writing-Inline-FSM-Classes">write the FSM class</a> 
	for an in-line state machine;</li>
	<li>How to <a href="Instantiating-Inline-FSMs">instantiate in-line 
	state machines</a>;</li>
	<li>Writing an <a href="Writing-Tokenisers">input event 
	source (tokeniser)</a>;</li>
	<li>How to <a href="Writing-Offline-FSM-Classes">write the FSM class</a> 
	for an offline state machine;</li>
	<li>How to <a href="Instantiating-Offline-FSMs">instantiate and use</a> 
	an offline state machine;</li>
	<li>The <a href="Parselr">ParseLR</a> command-line tool used to create 
	source code for offline state machines.</li>
	<li>You may <a href="Disclaimer">download</a> the toolkit, this 
	documentation, and the source code for the examples, provided you agree to the
        disclaimers and licence conditions stipulated on this download page.</li>
</ul>

