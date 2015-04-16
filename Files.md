##Cylon.h
![centurion](https://cloud.githubusercontent.com/assets/2531841/6560109/354b9996-c64d-11e4-9b17-1e6865cd2378.png)  
_"By your command," - Cylon Centurion_  

The Cylon header contains [structure definitions](https://github.com/mindaptiv/Saul/wiki/Structures) for several container types, and is meant to be platform agnostic and duplicated across all platforms for the [Final Five Project](https://github.com/mindaptiv/Saul/wiki/About).  For that reason, this header avoids utilizing any Windows specific class definitions or includes.  

##Cylon.java
_**eye moves back and forth** - Cylon Centurion_

Cylon.java contains the Java version of the native code cylonStruct structure found in Cylon.h.  All variables are represented using Java versions of classes to allow for fast interface between this class and the Android/Java API's.  The file also contains specific implementations of the methods listed in Saul.java that are tuned specifically to the Cylon class.

##Saul.java
_"I'll save it for a special occasion," - Saul Tigh_

Saul.java contains the public Saul interface, with a list of producer function names and a key event handler for other classes (like Cylon.java) to implement.  Realistically this could all be relocated into Cylon.java, but a file with the name "Saul" was kept to stick with the Final Five naming convention with an actual source code file.

##Device.java




