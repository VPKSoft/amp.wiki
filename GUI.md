# The menu
## File menu
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_main_menu_4.jpg)  

### Album
The album menu allows to select the album for playback.

### Save current album as
Saves the current album with a new name and adds it to the *Album* menu:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_save_album_as_dialog.jpg)

**NOTE: The albums and the music data is saved into a [SQLite](https://www.sqlite.org/index.html) database, not as files in the files system. The previous album will also be kept.**

### New album
Creates a new empty album and adds it to the *Album* menu:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_new_album_dialog.jpg)

### Delete current album
Deletes the currently selected album. The *Default* album can not be deleted. **NOTE: No files are affected.**

### Select all
Selects all songs within the list of songs. Also works with <kbd>CTRL</kbd>+<kbd>A</kbd>.

### Playlist (m3u)
#### Create new album
Displays a select file dialog to import a [M3U](https://en.wikipedia.org/wiki/M3U) *.m3u* or *.m3u8* ([UTF-8](https://en.wikipedia.org/wiki/UTF-8)) playlist file as a new album.

#### Insert into current album
Displays a select file dialog to import a [M3U](https://en.wikipedia.org/wiki/M3U) *.m3u* or *.m3u8* ([UTF-8](https://en.wikipedia.org/wiki/UTF-8)) playlist file to the current album.

#### Export current album
Creates a new [M3U](https://en.wikipedia.org/wiki/M3U) *.m3u* or *.m3u8* ([UTF-8](https://en.wikipedia.org/wiki/UTF-8)) playlist file from the current album.

### Settings
Opens the [[Settings|Program settings]] dialog.

### Song information
Displays information of the selected music file. None of the data is editable. A sample of the dialog:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_song_info_dialog_1.jpg)

### Show all songs
Lists all the songs in the album even if the visible list is filtered. The shortcut key is <kbd>F9</kbd>.

## Queue menu
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_queue_menu_1.jpg)

### Save queue
Saves the current queue (if any) to the database. First you need to give a name to the queue - the default suggestion includes the date according to the system locale and a text *"Queue: Default"*:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_queue_dialog_1.jpg)  
After accepting or rejecting the save queue dialog there is no other user interaction.

### Load saved queue
This menu opens a *Saved queues* dialog which has all the queue snapshots from all the albums listed and this is also a management interface for the saved queues:  
![](https://raw.githubusercontent.com/VPKSoft/Wiki/master/amp%23/Images/gui_queue_dialog_saved_1.jpg)  
A queue snapshot can be loaded or appended with any album discarding the missing files of course.   This dialog also provides access to edit the saved queue snapshots, delete, load, import, export, *copy files* and append them on the current queue. *See: [[Managing saved queues|Managing saved queues]].*