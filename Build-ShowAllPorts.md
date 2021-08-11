You do not need to build the app unless you need the latest features. Binary releases and installers are stored in the [RELEASE](../../releases) section.

# Build with [Netbeans](https://netbeans.apache.org/download/index.html)
1. Download whole repository by clicking "[Code->Download ZIP](../../archive/refs/heads/master.zip)" for the latest code.
2. Download jar library [jSerialComm](http://fazecast.github.io/jSerialComm/ "") library, version 2.1.0 or higher
3. Download jar library [AppleJavaExtensions](http://www.java2s.com/Code/Jar/a/applejavaextensions.htm "") library for platforms other than macOS
4. Store both libs at a safe place
5. Start Netbeans
6. Menu: "File->Import Project->From ZIP"
7. Open downloaded ZIP, after a new Netbeans project is displayed in the left project tree
8. Right click on the project title 
9. Click on "Properties"
10. In the Project Properties dialogbox, click on "Libraries"
11. Click on the "+"-Sign next to "Classpath" and choose "Add JAR/Folder"
12. Choose one of the downloaded library JARs and repeat the procedure with the second one, delete old broken links if necessary. 
13. Press OK
14. Menu: "Run->Build Project (SerialLogger)" or press F11 (Compiled JAR is stored with libs in `dist/` directory)
15. Menu: "Run->Run Project (SerialLogger)" or press F6

Netbeans uses Apache's ANT to build the program. Unfortunately **ANT on the comnand-line** cannot uses Netbean's `build.xml` out of the box. Importing the project into **Eclipse** is also a manual process. 
 