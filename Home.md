Class Slack: https://fall2017introtovr.slack.com

## FINAL PROJECT REQUIREMENTS
- must be school-appropriate
- must use gaze interaction somehow
- muse use motion controller interaction somehow
- up to you whether to target Oculus + Vive (standing) or just Vive (room scale)

***
homework goes below here
***

# FINAL PROJECT DELIVERABLE, due Monday, Dec 18 (no class; that's just when files are due)
(group deliverable; 1 per group)
- upload a Windows build somewhere (via Slack, via Dropbox or Google Drive or private FTP, just put it somewhere)
- write 2 paragraphs: (a) description of the game, what are the mechanics and activities? (b) process of development, what design or coding problems did you encounter, and how did you attempt to solve it?
- video documentation:
     - demo and play the game, for at least 5 minutes
     - record in OBS, with a webcam view (Video Device Capture) + an in-game view (use Window Capture or Display Capture)... borrow a webcam from Brendan Byrne http://nyugamecenter.info/staff
     - someone should talk / narrate about what's happening in the game, give interesting commentary, ideally make jokes and be entertaining, etc. it's OK to write a script
     - upload somewhere (on Slack, to an unlisted YouTube, etc)
- TO SUBMIT: POST FILES / DOCS / LINKS IN YOUR GROUP'S SLACK CHANNEL before 11:59 PM EST on Dec 18th

***

# WEEKS 12-14: keep iterating!

***

# WEEK 11: keep iterating + start art-passing your prototype
- continue iterating on main game functionality / interactions
- replace placeholders for important items or NPCs with new art
- assemble at least 2 moodboards (15 images each) of how the game should look: (a) comparable games with similar art styles, (b) reference images for the actual things you want in your game... (do this TOGETHER, don't just assign one person to do this)

***

# WEEK 10: prepare for playtest next week
- your game won't feel playable, but it's still important that you test outside of your group next Monday (11/13)
- aim to prototype the most important core features!
- **FOR NEXT WEEK: INSTALL MAYA!**... if you do not have Maya already installed on your computer, you can get a free 3 year student license to Maya here: https://www.autodesk.com/education/free-software/maya (just make an account + use your NYU e-mail?)... for class, I will be using Maya 2018

***

# WEEK 9: iterate on final project!
- playable prototype, with all game systems working in some way
- playtest on Monday with people outside of your group

***

# WEEK 8: start a final project (groups of 2-4)
## make a Slack channel for your project group
and maybe invite me to it, so I can help you if you have problems?
## 3 paragraph / 1 page design document:
1. What is the project concept, and what will the player do in it? Why make that?
2. How big / long is the game? How many levels, or how big is the game world? What are those levels?
3. What challenges do you foresee in making this? What will you need help doing?
## try to prototype something very basic for next week
- what is the "core mechanic" of your experience? try to make that
- what will be hard / difficult to do? try to do that

***
***

# WEEK 7: make a more complex motion controller prototype

goal: make more use of the controllers...
- take the controller's rotation into account?
- let us press buttons or pick up more objects? etc
- code from class: [InteractionButton.cs](https://github.com/radiatoryang/fall2017_introToVR/blob/master/week07_moreControllers/Assets/scripts/InteractionButton.cs) and [MoreHandInput.cs](https://github.com/radiatoryang/fall2017_introToVR/blob/master/week07_moreControllers/Assets/scripts/MoreHandInput.cs)

# WEEK 6: make a simple motion controller prototype

NO CLASS ON MONDAY (10/16) - Robert is required to participate in a lecture series - sorry

goal: make something SMALL that uses motion controllers, and be ready to demo it on Wednesday

- if you just want motion controller position + rotation, [see NativeVRInput.cs](https://github.com/radiatoryang/fall2017_introToVR/blob/master/week06_introToControllers/Assets/scripts/NativeVRInput.cs)
- if you want motion controller buttons + more complex stuff, then use the [CameraRig] prefab + download the SteamVR integration, see [SteamVRButtons.cs](https://github.com/radiatoryang/fall2017_introToVR/blob/master/week06_introToControllers/Assets/scripts/SteamVRButtons.cs)
- if you want to use Valve's simplified built-in system, with non-VR fallback, then use the SteamVR/InteractionSystem/Core/Prefabs/Player.prefab + see [InteractionSystemInput.cs](https://github.com/radiatoryang/fall2017_introToVR/blob/master/week06_introToControllers/Assets/scripts/InteractionSystemInput.cs)

SUGGESTIONS:
- add colliders / triggers to the controller objects?
- don't try to do anything that requires 2 interchangeable controllers at the same time (e.g. a bow and arrow), it gets pretty complicated... it's maybe manageable if you have 1 controller permanently be a bow, and 1 controller permanently be the arrow, though

***


# WEEK 5: more complex gaze interactions
- iterate on your VR scene (or build a new one, if you want) that uses more complex gaze interactions...
        - let us gaze at more than one thing at a time?
       -  use the RaycastHit.point of our gaze for something?
- be ready to show your changes / progress in class!
- no class next Monday (November 9), only class on Wednesday next week (intro to motion controllers)

***
***

# WEEK 4: gaze interactions
- prototype a VR scene that uses "gaze triggers"
	- you can reuse your previous work if you want
	- or you can build a new scene, if you want
- you need at least *3 different gaze triggers* to interact with? for example:
	- look at a door, and a scary clown pops out?
	- look at a puppy, and it bounces / looks at you / woofs?
	- look at a student, and they start crying
- code from lecture is here: https://github.com/radiatoryang/fall2017_introToVR/tree/master/week04_raycastGaze/Assets/scripts
- be ready to demo on Monday

***

# WEEK 3: guided tour / roller coaster (goal: practice scripted VR locomotion)
- you can: use same scene and add on to it? or make a new scene?
- you must use Timeline to move the player around (refresher / tutorial: https://www.youtube.com/watch?v=xLNAvVg68pg)
- you must use at least 2 triggers along the path (refresher / tutorial: https://unity3d.com/learn/tutorials/topics/physics/colliders-triggers) to trigger stuff like fireworks, or sounds, or doors opening, or monsters popping out, etc.
- it should last at least 1 minute, and ideally it loops around so you don't have to manually restart everything (remember: you can set "Wrap Mode" to "Loop" in your Playable Director component)
- up to you: comfortable or nauseating?

### VR comfort vs nauseating?
- nauseating VR experiences do this:
	- BAD: roll the camera view (tilt the horizon)
	- BAD: rotate the player vehicle quickly
	- BAD: rotate in different directions in rapid succession
	- BAD: moving the player up and down, or side-to-side, relative to the way they're looking
        - BAD: surprise the player with movement
	
- comfortable VR experiences do this:
	- GOOD: telegraph / foreshadow any movement or rotation (build a track, which shows where you're going to go?)
	- GOOD: move slowly, at constant speed, no acceleration or gradual speed-up / slowdown
	- GOOD: always move "forward" (relative to player facing / vehicle facing)

***

# WEEK 2: simple VR standing scene, due Sept 18

## build (and/or port) your scene into VR
- you can build a new scene, or add on top of your existing scene
- try to add moving objects, use simple C# scripts maybe?
- MAC USERS, MAKE SURE YOU INSTALL THE "WINDOWS STANDALONE" BUILD TARGET or else you cannot build out to VR
- on Monday, we will do short playtest sessions of our scenes

## WEEK 2, VR REQUIRED PLAYING
- if you haven't used a Vive before, **spend at least 1-2 hours in the Vive**
- after every hour, TAKE A BREAK! if you feel dizzy or uncomfortable, TAKE A BREAK! etc
- to browse Steam inside VR, press the bottom button on the Vive controller
- near Washington Square, VR machines are also available for you at the LaGuardia Co-Op

#### 1. START WITH:
- The Lab

#### 2. THEN PLAY AT LEAST 15 MINUTES OF EACH:
- TiltBrush
- Fantastic Contraption

#### 3. THEN PICK 4 OR MORE THINGS FROM THIS LIST AND PLAY THEM, ACCORDING TO YOUR OWN INTERESTS:

NARRATIVE (looking at stuff, environmental storytelling)

- Rose And I / Allumette (very pretty well-animated sit-and-watch pixar-ish 20 minute short)
- Price of Freedom (pretty well-done murder mystery conspiracy thriller, lots of environmental storytelling)

SHOUT-AT-YOU-AND-DO-STUFF (active performative narrative, voice over yells at you and you do stuff and it reacts to you)

- Accounting (comedy, by one of the Stanley Parable designers + Rick and Morty creator)
- Job Simulator (comedy, current critical and commercial darling, lots of stuff to do)

GAMEY-GAMES (kinda obvious, but pretty popular and kinda interesting)

- Budget Cuts Demo (stealth fps with novel movement mechanic)
- Vanishing Realms (boring generic whatever fantasy RPG but it's popular for some reason)
- AudioShield (procedural music rhythm action, attempt at AudioSurf in VR, supposed to resemble human dancing)

SHOOTERS (super super obvious concepts, but very polished and very popular)

- Space Pirate Trainer (very "pure" shooter)
- Robo Recall (very good graphics and production values by the makers of Unreal... Oculus only)
- Raw Data (polished shooter loaded with a lot of content)
- Arizona Sunshine (fancy graphics zombie whatever)

BETTER SHOOTERS (stuff that, to me, hints at the potential of VR better than other stuff)

- Sairento VR (complicated shooter, lots of movement and slow motion, only play this if you've played a lot of other stuff already)
- Holopoint (the first VR archery game, but still pretty challenging and interesting)

EXPERIMENTAL (stuff that isn't about shooting people)

- Lune
- Blortasia
- Google Earth (try it with safeguards both on and off)
- Diorama no. 3

***

# WEEK 1: intro to VR, due Sept 11
- MAC USERS, MAKE SURE YOU INSTALL THE "WINDOWS" BUILD TARGET
- sign-up to the class Slack (link at the top)

## build a non-VR first person 3D scene prototype
- be creative; what would be an interesting scene to witness inside VR? we'll port the scene to VR next week
- build a small scene out of primitives (cube, sphere, cylinder, capsule, etc) 
- use at least 100+ objects (hint: build a tree, then duplicate that tree (Ctrl+D / Cmd+D), etc)
- use different colors, create new materials and assign them to your objects
- make your own skybox too... [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- when you're done, post an in-game screenshot in the class Slack #general channel