<h2>Sample: A Pedestrian Crossing Controller</h2>
<p>This example implements a traffic light controlled pedestrian crossing. The 
user interface is implemented as a Blazor web application, and displays a traffic 
light, and a pedestrian control. When the pedestrian presses the button, 
the traffic light sequences to Red via Yellow, then indicates to the pedestrian 
that it is safe to cross. After a crossing period, the pedestrian indicator 
switches to an indication that it is no longer safe to cross, then after a 
safety interval the light sequences back to green to allow vehicles to move 
again.</p>
<p>This sample demonstrates the use of an inline state machine, with actions 
written into the user's state machine class, but <span lang="en-gb">called from 
the transitions in</span> the grammar 
description.</p>
<p>The sample code for the application is divided into two projects. <code>
PedXDemo</code> contains the Blazor-based Web UI, and <code>
PedXController</code> contains the implementation of the finite state 
machine, built using the grammar-generated state machines of the ParseLR 
toolkit.</p>
<p>The source code and grammar files for the projects in this 
example will be found in the <code>TrafficLightControllerExample</code> folder.</p>