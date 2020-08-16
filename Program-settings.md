# The program settings are kept quit simple and minimal as possible. The main settings window with both tabs:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/settings_1.jpg) 
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/settings_2.jpg)

## Quiet hours
This setting allows the program to enter into a quiet mode on specified time interval. I.e. small hours, night, etc to keep the peace within the neighborhood. 
There are two options:  
* Pause on quiet hours
* Decrease volume on quiet hours by given percentage

Just enable the setting and keep the peace if you wish to do so 😉

## Remote control API
The remote control API is a [SOAP](https://en.wikipedia.org/wiki/SOAP) web service to allow another software to remote control the playback. This will require some understanding in actual programming and may be used as you wish 😏

## Latency
The *latency (ms)* setting should decrease audio stutter with [NAudio](https://github.com/naudio/NAudio).

## Language
The software can be localized to different languages. The localized languages are listed in the drop-down menu for user selection.

## Modified randomization
The modified randomization allows the user to give weight on different properties of the music database - thus modifying the priority of randomization. The tolerance percentage indicates how much the biased randomization allows out of the range hits with the randomization procedure.  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/randomization_priority_1.jpg)

## Album naming
This allows the user to define how the songs are displayed within the album. Usually the default settings are enough, but are easy to change in case one wishes to do so (they are not so complex as they look 😁).  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/album_naming_1.jpg)  
There are few pre-defined properties to build your naming instruction with. The instructions can either be added via the *Add selected item to the album/song naming* button or by dragging and dropping via the right mouse button. The sample is shown for bot naming instructions as they change.  
The number item in the items which contain a number is indicated via circumflex accent (`^`).
