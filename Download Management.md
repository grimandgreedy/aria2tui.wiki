q## Adding downloads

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

Select the downloads for which you wish to change the options and hit return to go to the operations menu. You can either change the options in a Picker by changing the values for the given keys or you can change them in nvim by adding key-value pairs. Furthermore, you can change the options for each selected download task--i.e., you will set the options `n` times for `n` downloads--, or you can change the options for all selected tasks--i.e., you set the options once and they are applied to all selected download tasks.

### Changing the download directory
 1. Select the downloads for which you wish to alter the download directory and hit enter
 2. Select "Change Options Picker (For all selcted)"
 3. Type "f" to filter and then type "dir" and hit return
 4. Hit 'e' to edit the dir and set it to whatever you wish.
 5. Press return to submit your changes.
 6. When you return to the downloads page you should see that the output directory has been changed for all selected tasks

<div align="center"> <img src="assets/change_directory.gif" alt="themes" width="70%"> </div>
### Changing the name of a download

**Note**: This will restart the download

 1. Select the downloads for which you wish to alter the download directory and hit enter
 2. Select "Change Options Picker (For each selcted)"
 3. Type "f" to filter and then type "out" and hit return
 4. Hit 'e' to edit the cell and set it to whatever filename you wish.
 5. Press return to submit your changes.
 6. When you return to the downloads page you should see the altered filename(s).
