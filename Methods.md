#com.mindaptiv.saul
##Cylon.java
###Constructor
Standard constructors for creating new instances of the appropriate classes.
* **public Cylon(Context context)**
 * This constructor initializes a new Cylon object, grabbing the context (assumed to be supplied by the main Activity class of the current Android app) in the argument field, and then calling all of the Producer functions to populate the rest of its data members to the best of its ability.

###Producers 
Producer functions are implemented from the Saul interface located in Saul.java.  These functions make calls to Java and Android API's to get relevant user, OS, and hardware information.  After retrieving this information, these functions format, and store the data in the calling Cylon object.
* **pubic void produceUsername(Cylon saul)**
 * Currently unused.

* **public void produceDeviceName()**
 * This function sets the calling Cylon's deviceName field to the retrieved value from Android's android.os.Build.MODEL variable.

* **public void produceDateTime()**
 * This function creates a new java.util.Date object, java.util.GregorianCalendar object, and java.util.TimeZone object.  The Cylon's dst value is set based on the time zone's inDaylightTime() result.  The minutes-based timeZone value of the Cylon is calcualted by dividing the zone's getRawOffset() by 60,000, while the string-based timeZone value is retrieved using the TimeZOne getDisplayName() call.  The day, date, month, year, milliseconds, seconds, minutes and years values are pulled from the calendar object and then error checked before being stored.

* **public void produceProcessorInfo()**
 * This function set the Cylon's architecture value to the result of System.getProperty("os.arch"), with a default value of "0" if nothing is located.  Variables that were present in the original cylonStruct that could not be retrieved in the Java/Android API's are set to 0 as a default/placeholder.  To retrieve the hertz of the CPU, a RandomAccessFile is created that reads from the file handler for "cpuinfo_max_freq".  When reading is completed, teh file is closed, and the value is converted from Kilohertz to Hertz (with a default value of 0.0f if any exceptions are thrown).  An inner-class, CpuFilter (based on FileFilter interface), is used to inspect the files found in the directory "sys/devices/system/cpu/", with the filter applied, the code counts how many resulting files are available and uses this count to set the number of cores/processorCount for the calling Cylon.  If an exception occurs, the value defaults to 1.

* **public void produceMemoryInfo()**
 * The 32/64 value of the Cylon's osArchitecture field is set by calling System.getProperty("sun.arch.data.model").  If the string is found to be either "32" or "64", the Cylon's value is set accordingly, defaulting to 0 in all other cases.

* **public void produceInputDevices()**
 * 
###Key Listener

##Device.java
###Constructor

###Producers

##Controller.java
###Constructor

###Producers

##Display.java
###Constructor

###Producers
