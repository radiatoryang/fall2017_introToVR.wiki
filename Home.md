Class Slack: https://fall2017introtovr.slack.com
- we will use this to communicate instead of e-mail
- click the "signup" link at the bottom of the page, use your @nyu.edu email address
- use your preferred first name / last name
- highly recommended to get the Windows / OSX desktop app: https://slack.com/downloads/

***
homework goes below here
***

# WEEK 1: intro to VR, due Sept 11
- MAC USERS, MAKE SURE YOU INSTALL THE "WINDOWS" BUILD TARGET
- sign-up to the class Slack (link at the top)

## build a non-VR first person 3D scene prototype
- be creative; what would be an interesting scene to witness?
- build a scene out of primitives (cube, sphere, cylinder, capsule, etc) should have 100+ objects (hint: build a tree, then duplicate that tree (Ctrl+D / Cmd+D), etc)
- no default Unity colors! make your own skybox too... [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- translate the pseudo code below into a first person mouselook script
- when you're done, post an in-game screenshot in the class Slack #general channel

<pre><code>// put this script on your Main Camera

// declare this variable OUTSIDE of Update
declare a "float" variable called "pitchRotation"

UPDATE:
	// get mouse input
	declare a "float" variable called "mouseX", set it equal to "Mouse X" input axis
	declare a "float" variable called "mouseY", set it equal to "Mouse Y" input axis
	
	// horizontal mouse look
	transform.rotate left/right with "mouseX"
	
	// calculate vertical mouse look
	add "mouseY" to "pitchRotation"
	clamp "pitchRotation" between -80f and 80f
	
	// apply vertical mouse look, and also unroll the camera
	set this transform's euler angles: set X angle to "pitchRotation", set Y angle to itself, set Z angle to 0f
</code></pre>
