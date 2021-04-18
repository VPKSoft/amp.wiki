# Keep it simple
*The program settings are kept quit simple and minimal as possible. The main settings window with both tabs:*

![image](https://user-images.githubusercontent.com/40712699/114491537-71143100-9c1f-11eb-9d4c-4a15b418005c.png)
![image](https://user-images.githubusercontent.com/40712699/114491614-92751d00-9c1f-11eb-8dd5-f0c7dea9df37.png)
![image](https://user-images.githubusercontent.com/40712699/114491733-c4867f00-9c1f-11eb-8b19-0ee7889d573d.png)

## Main
### Quiet hours
This setting allows the program to enter into a quiet mode on specified time interval. I.e. small hours, night, etc to keep the peace within the neighborhood. 
There are two options:  
* Pause on quiet hours
* Decrease volume on quiet hours by given percentage

Just enable the setting and keep the peace if you wish to do so 😉

### Latency
The *latency (ms)* setting should decrease audio stutter with [NAudio](https://github.com/naudio/NAudio).

### Language
The software can be localized to different languages. The localized languages are listed in the drop-down menu for user selection.

### Modified randomization
The modified randomization allows the user to give weight on different properties of the music database - thus modifying the priority of randomization. The tolerance percentage indicates how much the biased randomization allows out of the range hits with the randomization procedure.  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/randomization_priority_1.jpg)

### Album naming
This allows the user to define how the songs are displayed within the album. Usually the default settings are enough, but are easy to change in case one wishes to do so (they are not so complex as they look 😁).  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/album_naming_1.jpg)  
There are few pre-defined properties to build your naming instruction with. The instructions can either be added via the *Add selected item to the album/song naming* button or by dragging and dropping via the right mouse button. The sample is shown for bot naming instructions as they change.  
The number item in the items which contain a number is indicated via circumflex accent (`^`).

### Check for updates
The philosophy 🤔 of software accessing the internet with me is that user must authorize this. So that is why you must check the *Check for updates upon startup* check box if you want to allow the software to check for new versions. 

## Additional
### Audio visualization
The audio visualization brings a spectrum analyzer graph on the main window. This can either be a line or a bar graph and with audio channels combined or independent.
The *Visualization size of the main window area* indicates a percentage of how much cover is given for the graph. 

### Memory buffering
The memory buffering setting allows music files to be loaded directly in the memory to prevent audio stutter when the system is having a high level of disk I/O operations ongoing. The memory limit can be defined by the user.

### Stack queue
The stack queue is sort of a party saver in case there is music queued and the queue runs out 🥳 The stack queue keeps pushing the played song to the back of the queue. In case the *Randomize stack from top (percent)* is set above zero the queue keeps on randomizing it self with the given percentage amount from the bottom of the stack each time a new song starts playing. Sample picture:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/random_percentage_1.jpg)

### Display volume settings and points on the UI
A value indicating whether to display the volume and song rating controls by default on the top of the window.
![image](https://user-images.githubusercontent.com/40712699/114492148-a3725e00-9c20-11eb-8a04-c70acc13601b.png)

### Auto-hide album image window
If the value is set and the song contains no album image the album image display is set to be invisible.

## Remote control

### Remote control API
The remote control API is a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) web service to allow another software to remote control the playback. This will require some understanding in actual programming and may be used as you wish 😏

By default the API is not enabled. The default port for the API is *11316* and once you enable the API the software should respond to query such as this http://localhost:11316/api/ok with an OK message:

![image](https://user-images.githubusercontent.com/40712699/114587136-09e19580-9c8e-11eb-9cc0-a85964706a1d.png)

Read more from the [API definition](API-definition).

## The file menu on the settings dialog
There is also a menu in the settings dialog for some not very often used features:

![image](https://user-images.githubusercontent.com/40712699/114589800-b15fc780-9c90-11eb-9239-781a9f16602b.png)

### Localization
This menu launches the localization application so that the software can be translated to different languages.

### Dump language
Exports all new localizable items from the UI to the translation [SQLite](https://www.sqlite.org) database.

### Database management
Opens a management window containing some tools to keep the amp# music database in condition.

![image](https://user-images.githubusercontent.com/40712699/115149349-4e917600-a06c-11eb-9285-886e0ac2af7e.png)

#### Update file locations.
Opens an open directory dialog for the application to roam to update locations for moved files within the file system. The file matching is based on the file name and it's size.

#### Delete non-existing songs
Removes items from the amp# database which don't exist in the file system anymore. The operation can't be undone.

#### Export user data
Exports the user data to a ZIP file (amp# database and settings) for backup or for moving the data to another computer purpose.

#### Import user data
Imports the user data from a ZIP file (amp# database and settings) to amp# data path. All existing data will be overridden.


**That is all for the settings for now...**