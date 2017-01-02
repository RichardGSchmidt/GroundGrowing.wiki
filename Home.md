Welcome to the GroundGrowing wiki!

Ground Growing is a project to build a Unity editor extension to procedurally generate spherical or flat terrain based using a C# implementation of Libnoise.

This is very much a work in progress, so check back later for further implementations.

Screen Captures of Current Build:

![Color Representation of Spherical Hieghtmap](http://i.imgur.com/kYG9Xas.jpg)

![example seamless noise generated terrain mesh](http://i.imgur.com/CWorynh.jpg)

![Same map as gradient noise.](http://i.imgur.com/ramxr2S.jpg)

![Image of distortion at poles](http://i.imgur.com/yAP2reP.jpg)

Notice the distortion at poles, this is because of the way unity makes spheres, I'm working on my own custom sphere project to procedurally generate the sphere in a way that also matches the height map (which will eventually replace the sphere primitive used currently).
