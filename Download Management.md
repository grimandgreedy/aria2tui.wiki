## Adding downloads

Downloads can be added from the main menu.

1. **Main Menu::Add Download**: A simple form to enter the download info and set basic options
1. **Main Menu::Batch Add Downloads**: This will open nvim to allow you to specify as many downloads as you like with whatever config options that you like
3. From your **browser** (most common, see below)




### Browser extensions

These are my go-to aria2c extensions for adding downloads from a browser:

**Firefox**
 - Aria2 Integration [store](https://addons.mozilla.org/en-US/firefox/addon/aria2-extension/) [github](https://github.com/baptistecdr/aria2-extensions)
 - Aria2 Download Manager [store](https://addons.mozilla.org/en-US/firefox/addon/aria2-integration/) [github](https://github.com/RossWang/Aria2-Integration)

**Chrome**
 - Aria2 Integration [store](https://chromewebstore.google.com/detail/aria2-integration/hnenidncmoeebipinjdfniagjnfjbapi) [github](https://github.com/baptistecdr/aria2-extensions)
 - Aria2 Explorer [store](https://chromewebstore.google.com/detail/aria2-explorer/mpkodccbngfoacfalldjimigbofkhgjn) [github](https://github.com/alexhua/Aria2-Explorer)

j## Batch adding

Sample input file example for batch adding downloads:
```
https://docs.python.org/3/_static/py.svg
    pythonlogo.svg
    dir=/home/user/Pictures
    pause=true
    user-agent=Mozilla/5.0 (iPhone; CPU iPhone OS 16_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.5 Mobile/15E148 Safari/604.1
```

The full list of options that can be seen [here](https://aria2.github.io/manual/en/html/aria2c.html#input-file).

One nice thing about this method is that you can just dump a bunch of links into the file and have them download.

Note: This is very useful for scraping sites with scripts. Simply restructure your scripts so that they copy to the clipboard in this format---or have your scripts send them straight to aria2c.

## Changing download options

The download options can be set when the download is added whether in nvim or via the add download form.

When you wish to set the same options for multiple downloads it is often easier to add the downloads and then change them all at once.

After selecting your desired downloads, open the operations menu and choose "Change Options...". You can modify options for all selected downloads in a form or it can sometimes be quicker in Neovim.


### Example: Changing the download directory
 1. Once you have selected the download(s) choose "Change Options"
 2. Go to the "dir" key and press <Return> to open yazi to select a directory, or press 'e' to type out the directory.
 3. Select save.
 4. When you return to the downloads page you should see that the output directory has been changed for all selected tasks

<div align="center"> <img src="assets/change_options.png" alt="themes" width="100%"> </div>


**Note**: If you edit in nvim missing key/value pairs will be ignored. So if you want to change the dir of multiple downloads, then select "Change Options Picker (For all selected)", select all of the text and simply replace it with, say, `dir=~/folder222/`.



### Changing the name of a download

**Note**: This will restart the download
 1. Once you have selected the downloads choose "Change Options Picker (For each selcted)"
 2. Type "f" to filter and then type "out" and hit return
 3. Hit 'e' to edit the cell and set it to whatever filename you wish.
 4. Press return to submit your changes.
 5. When you return to the downloads page you should see the altered filename(s).
