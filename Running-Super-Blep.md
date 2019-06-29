# Java runtime environment

The most common problem encountered by users is a missing or bad Java installation
* On Windows: Open a command prompt (search "cmd" in the start menu) and enter `java -version`
![Windows command prompt](https://github.com/peron1000/ArenaShooter/blob/master/web/res/tuto_java_version.jpg)

* On Linux: Open a terminal and enter `java -version`

You should see something that looks like the following: 
```
java version "1.8.0_201"
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-bit Server VM (build 25.201-b09, mixed mode)
```
If you get something similar, Java is properly installed on your machine.
If not, your Java installation is missing or incorrect and you should [install a Java Runtime Environment](https://java.com/en/download/)

# Java is installed, but the game doesn't start
To troubleshoot these errors, we recommend running the game by opening a terminal in the game folder and entering `java -jar ./SuperBlep-1.0.0.jar` (change the file name for the jar to the one you have). This will give you more detail about what went wrong.

Some common issues:
* This can be due to your graphics card not supporting the minimum required OpenGL version for Super Blep. Make sure your graphics card supports OpenGL 3.2
* On linux, only X Window is supported at the moment. GLFW should support Wayland in a future release, we will update the game when it does.

# Corrupted graphics
This mostly happens on Intel integrated graphics and is due to bad graphics drivers (or our code doing weird things with graphics that other drivers manage to deal with, but that shouldn't be the case as we only use basic functionalities).

Make sure your graphics drivers are up to date and, if you can, run the game using your graphics card.