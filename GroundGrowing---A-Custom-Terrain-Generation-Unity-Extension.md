Welcome to the GroundGrowing wiki!

Ground Growing is a project to build a Unity editor extension to procedurally generate spherical or flat terrain using a C# implementation of Libnoise, an open source coherent noise generation library (see http://libnoise.sourceforge.net/ for more info on Libnoise, all of the documentation is in C++ though).

This is very much a work in progress, so check back later for further implementations.

Screen Captures of Current Build:

This is sphere colored based on the values of a generated seamless noise map.
![Color Representation of Spherical Hieghtmap](http://i.imgur.com/kYG9Xas.jpg)

Everything is currently designed to be run directly from the editor, the play button does nothing.
![Editor Functionality](http://i.imgur.com/lHxJwY7.png)

This is by design, the goal is to build this from the ground up as a modular tool-kit for game design.


Color height map
![example seamless noise map](http://i.imgur.com/CWorynh.jpg)

The Same map as a grey scale noisemap.
![Same map as gradient noise.](http://i.imgur.com/ramxr2S.jpg)

Texture above, wrapped to a sphere.
![Image of distortion at poles](http://i.imgur.com/yAP2reP.jpg)

Notice the distortion at poles, this is because of the way unity makes spheres, I'm working on my own custom sphere project to procedurally generate the sphere in a way that also matches the height map (which will eventually replace the sphere primitive used currently).
