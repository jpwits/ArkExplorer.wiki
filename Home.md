# Welcome to the GoPyramid wiki!

!!!This page is currently being updated!!!

## Demo
Please go to the following link for a Demo : htt...

## The current Graphics Engine Setup
I'm currently running the map under the Quake 3 Arena Engine, since this engine had the necessary performance, reliability, Tools and can be forked from HitHub open source. please find it under https://github.com/id-Software/Quake-III-Arena. (TODO Fork)
For the purposes of Go Pyramid you only need the binaries, Quake 3 Arena can be obtained from a lot of places on the internet legally without any cost. I downloaded mine from http://www.oldpcgaming.net. (Note: Select the setup inside Quake 3 folder not the one in the root, think this worked on older platforms). This was the original release of Quake 3 Arena and it will still ask u for a CD-Key.
Next step is to download the Quake 3 Arena Point Release v 1.32 and install this over the original version installed in the previous step (I got it from www.fileplanet.com).

Blog refs : .....

## Conversion of Maps from .skp (Sketcup) to .Map Files
-I enjoy Sketchup since I feel it one of the best 3D graphics editors out there, u can register and use there online version for free at www.sketchup.com . They also have a large set of starting samples in the 3D warehouse at https://3dwarehouse.sketchup.com/. 
When it comes to the pyramids of Giza there is plenty to pick from, I used one I believed will not be to heavy on graphics processing. I used the this one https://3dwarehouse.sketchup.com/model/27237fdaf55dd58ff0725315050aa28f/Great-Pyramid-of-Giza-with-internal-structures-to-scale from Finnian O.
Once u loaded the Pyramid.skp file into Sketchup save it as a Pyramid.stl file.

Once u got your Pyramid.stl file u need to convert it to a map file. Again plenty of apps to pick from, I decided on Blender (2.79b) since it comes with a Quake 3 map exporter plugin.
You can get blender from here : https://www.blender.org/ and u can download the plugin from github at https://github.com/sambler/myblendercontrib/tree/master/io_scene_map to export to the map, please check the site for how to add to blender.
Blog refs : .....

#Create BSP files for the Map
The map file u created is now a direct translation from the sketcup file, but note that sketchup store it graphics in vertexes (collection of 3 points in space, while game graphics engines prefer brushes collection of 4 points in space, thus to be more block orientated to enhance the game play.
To Create this game play file u will need a Radiant tool of some sort to compile it into BSP format, I recommend any of the following, I used NetRadiant 1.5.. , but u can use any of the following
Q3Radiant (Original Quake 3 Editor)
GtkRadiant
NetRadiant (Note all the Radiants are different GUI's on the Q3Radiant Engine - thus the Quake 3 Editor)
Trenchbroom (Awesome editor, only 3D interface that works)

Net Radiant comes with a BSP exporter, but also registers your component in quake via Q3Map2(...) which is handy.
[Need contrib on Q3Map2 here!]

#Upload Map files into the Graphics Engine

#Setup, Edit and Start of Map in Quake 3 Desktop

#Host your Architectural wonder on the internet for all to explore

#Acknowledgements

