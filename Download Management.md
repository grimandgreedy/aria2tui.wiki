## Adding downloads

To add downloads simply go to the main menu and select "Add Download Tasks". You can add any links you wish to download with any options (key-value pairs separated by =) indented beneath.

**Note**: The filename can either be given directly below the link with no key (but still indented) or it can be explicitly specified with the key 'out' (`    out=filename.txt`).


```
https://docs.python.org/3/_static/py.svg
    pythonlogo.svg
    dir=/home/user/Pictures
    pause=true
    user-agent=Mozilla/5.0 (iPhone; CPU iPhone OS 16_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.5 Mobile/15E148 Safari/604.1
```

The full list of options that can be seen [here](https://aria2.github.io/manual/en/html/aria2c.html#input-file).

### Browser extensions

These are my go-to aria2c extensions for adding downloads from a browser:

**Firefox**
 - Aria2 Integration [store](https://addons.mozilla.org/en-US/firefox/addon/aria2-extension/) [github](https://github.com/baptistecdr/aria2-extensions)
 - Aria2 Download Manager [store](https://addons.mozilla.org/en-US/firefox/addon/aria2-integration/) [github](https://github.com/RossWang/Aria2-Integration)

**Chrome**
 - Aria2 Integration [store](https://chromewebstore.google.com/detail/aria2-integration/hnenidncmoeebipinjdfniagjnfjbapi) [github](https://github.com/baptistecdr/aria2-extensions)
 - Aria2 Explorer [store](https://chromewebstore.google.com/detail/aria2-explorer/mpkodccbngfoacfalldjimigbofkhgjn) [github](https://github.com/alexhua/Aria2-Explorer)

## Changing download options

The download options can be set when the download is added with indented key-value pairs as stated above, but they can also be set after the downloads have been added.

When you wish to set the same options for multiple downloads it is often easier to add the downloads and then change them all at once.

After selecting your desired downloads, open the operations menu and choose "Change Options...". You can modify options either within a Picker by adjusting the values for specific keys, or directly in Neovim by adding key-value pairs. Additionally, you have the option to set options individually for each selected download task (setting options `n` times for `n` downloads) or once for all selected tasks, applying the settings to every selected download.



### Changing the download directory
 1. Once you have selected the downloads choose "Change Options Picker (For each selcted)"
 2. Type "f" to filter and then type "dir" and hit return
 3. Hit 'e' to edit the dir cell and set it to your desired location.
 4. Press return to submit your changes.
 5. When you return to the downloads page you should see that the output directory has been changed for all selected tasks

<div align="center"> <img src="assets/change_directory.gif" alt="themes" width="100%"> </div>


**Note**: If you edit in nvim missing key/value pairs will be ignored. So if you want to change the dir of multiple downloads, then select "Change Options Picker (For all selected)", select all of the text and simply replace it with, say, `dir=~/folder222/`.



### Changing the name of a download

**Note**: This will restart the download
 1. Once you have selected the downloads choose "Change Options Picker (For each selcted)"
 2. Type "f" to filter and then type "out" and hit return
 3. Hit 'e' to edit the cell and set it to whatever filename you wish.
 4. Press return to submit your changes.
 5. When you return to the downloads page you should see the altered filename(s).
