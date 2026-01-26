## Adding Torrents
To add torrents you can:

1. **Add from the browser**: [set aria2tui as the default magnet link handler](https://github.com/grimandgreedy/aria2tui/wiki/Default-Magnet-Link-Opener)
2. **Main Menu::Add torrent file**: select a torrent file from the main menu
3. **Main Menu::Add download**: Add a magnet link in the normal download form
4. **Main Menu::Batch add downloads**: Paste magnet links and/or file paths into neovim buffer and set options

### Batch adding

Magnet links and files can be batch added just like direct downloads. Note that bittorent downloads have different options that can be set in aria2c.

```
magnet:?xt=urn:btih:...
magnet:?xt=urn:btih:...
    dir=/home/user/Books/
/home/user/file.torrent
```


**See**: [Making Aria2c the Default Magnet Link Opener](https://github.com/grimandgreedy/aria2tui/wiki/Default-Magnet-Link-Opener).

## Inspecting torrent files

From the DL Files Info pane (press `'` to open the pane, `"` to cycle through available panes) you can see a listing of the torrent files. The files which are to be downloaded are prefixed with `[*]` and those that are to be skipped are prefixed with `[ ]`.


<img width="800" alt="DL Files Pane" src="https://github.com/user-attachments/assets/a9703593-06bd-401d-92fb-625cf011709e" />



To see the full listing of files you can select the download task and then choose "DL Info: Files" from the operations menu.

<img width="800" alt="Select Torrent Files" src="https://github.com/user-attachments/assets/c1f2be12-3a47-41f1-9c57-1c6d5431b013" />


## Skipping files

To skip downloading certain files in a torrent you can do the following:

 1. Once the torrent has been added, select it from the list and hit return
 2. Select "Modify torrent files" from the operations menu
 3. Select which files to download and hit return
    - by default, all are selected
 4. When you open the Files Info pane you should see that the downloads you selected are prefixed with [*]

 **Note**: You cannot change the options for a completed download task. If you want to download a skipped file then you will need to re-add the torrent.

### Skipped files may still be partially downloaded

The torrent pieces that you need to download to complete the desired files may contain data from the files that you skipped. This is to be expected.

Aria2c can delete those partially downloaded files automatically if you set `bt-remove-unselected-file=true` in your `~/.config/aria2/aria2.conf` file.

## Renaming torrent files

**Caution**: Torrent files that are renamed will be started anew.

To skip certain files from being downloaded you can do the following:

 1. Once the torrent has been added, select it from the list and hit return
 2. Select "Modify torrent files" from the operations menu
 3. Navigate to the file that you want to rename and hit 'e'
   - Note that the name you enter is relative to the global download directory. Thus if you have a torrent named `pics` with files `01.jpg`, `02.jpg`, etc., the name for `01.jpg` is actually `/pics/01.jpg` and if you change it to `01.jpg` (without the directory), then it will be downloaded to the parent folder.
 4. Rename any or all of the files in this fashion.
 5. Hit enter to submit your changes.
 6. When you open the Files Info pane you should see the modified file names.

 **Note**: You cannot change the options for a completed download task. If you want to download a skipped file then you will need to re-add the torrent.


