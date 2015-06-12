###Saul v1.0: Barebones
[Download Source (.zip)](https://github.com/mindaptiv/Saul/archive/v1.0.zip)  
[Download Source (tar.gz)](https://github.com/mindaptiv/Saul/archive/v1.0.tar.gz)  
[Release Notes](https://github.com/mindaptiv/Saul/releases/tag/v1.0)  
[Browse the Code](https://github.com/mindaptiv/Saul/tree/6b0cbe27329fda5ee1bbf4396e0e673eabc9426b)  

Barebones is the first, most basic version of the Saul library in support of the Final Five effort.  Barebones seeks out data from various Android API and Java calls and translates and stores returned metadata about the device, operating system, and user and stores the returned metadata in a Cylon object for later use.  Barebones does translation to strip all Android specific data-types out of the metadata, and store everything as traditional alpha-numeric types.  For contexts where Saul can not find certain data types, or the data does not exist, Saul will populate these fields with default values.

For a more in depth report on the features of this release, please read the [Release Notes](https://github.com/mindaptiv/Saul/releases/tag/v1.0)

###Saul v2.0: Marrow
[Download Source (.zip)](https://github.com/mindaptiv/Saul/archive/v2.0.zip)  
[Download Source (tar.gz)](https://github.com/mindaptiv/Saul/archive/v2.0.tar.gz)  
[Release Notes](https://github.com/mindaptiv/Saul/releases/tag/v2.0)  
[Browse the Code](https://github.com/mindaptiv/Saul/commit/c7e5e69b96874fffe73c7f5893bc22b12470abdd)  

Marrow is a refined version of the Saul library in support of the [Final Five Project.](https://github.com/mindaptiv/Saul/wiki/About)  Marrow seeks out data from various Android and Java API calls and translates and stores the returned metadata into a unified, platform agnostic mapping that is utilized across all platforms covered by the Final Five Project.  The retrieved data includes information about the hardware, operating system, and user, and is collected in the form of a [C++ structure](https://github.com/mindaptiv/Saul/wiki/Structures#struct-cylonStruct) to be used by a consuming application.  Marrow does translation to strip all Android specific data-types out of the collected information, and does additional conversion to convert the code from Java to C++ for use with native development efforts.  For fields where Saul does not have permission to access certain information, or the data does not exist, Saul will populate these fields with default values.

NOTE: Native code requires Android NDK to be installed and working correctly.

For a more in depth report on the features of this release, please read the [Release Notes](https://github.com/mindaptiv/Saul/releases/tag/v2.0)

###Saul v3.0: Sinew
Coming soon!

Sinew is currently in development.  Be sure to star [Saul](github.com/mindaptiv/saul), and follow [mindaptiv](github.com/mindaptiv) to stay up to date!