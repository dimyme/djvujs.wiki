 http://djvu.org/docs/2001_efficient_compression.djvu      just http

***

[djvu.org/docs/2001_efficient_compression.djvu](http://djvu.org/docs/2001_efficient_compression.djvu) markup as link, find right-click entry of DjVu-Viewer offering to open the file (circumventing the other add-on)

***


    plain link:   djvu.org/docs/2001_efficient_compression.djvu

in contrast, try experimenting with this link:

          http://portecle.sourceforge.net/webstart/portecle.jnlp
***
http://portecle.sourceforge.net/webstart/portecle.jnlp
***
associate .djvu filetype to open directly with ffox:

[ffox](http://kb.mozillazine.org/File_types_and_download_actions)  states that they couldnt fix a glaring bug since 2016. As a consequence, you cannot modify "open with" so firefox itself opens a certain filetype, such as djvu -files. Bummer! Fox gets into a nonsensical endless loop offering the same nonsensical option time and again. Bummer! (see the warning in the link above, acknowledging this, plus google produces tons of links where people complain about this and mozi//a in reply dances around the real issue.)

So an add-on author provided the fix which Mozilla Inc. cannot fix by themselves:

use this     https://addons.mozilla.org/en-US/firefox/addon/open-in-browser/    to modify "file opening" behaviour of the Fox, and see DJVU content straight away.

How to combine it with   https://addons.mozilla.org/en-US/firefox/addon/djvu-js-viewer/    which otherwise works?  If you manage to do it using the above links to working DJVU content, you can proudly call yourself a power-user. Well I failed with a plethora or errors, loops, freezes and WTFs.

But still one cannot open some "file123.djvu" directly with firefox and see the content straight away. Bummer! One still gets the darn "open with" dialogue like in a f.ing merry-go-round.
***
## Conclusion: WON'T_FIX

Mozilla intended Firefox to open (associated) HTML and .XPI files, but not much else. It is not possible to open e.g. DJVU files or EPUB-files directly (meaning by click on file in file-explorer KDE Dolphin or the likes). Bummer!

http://kb.mozillazine.org/Opening_files_using_plugins seems not to contradict this. In fact, the following quote was found inaccurate here:  
>It is also possible to invoke the associated plugin to automatically open a file by clicking on a direct download link (for example, a link to a .SWF or .MP3 file), by opening a bookmark to the file, or by using the browser to open a file stored locally on your computer.

***

### issues discussed at:
https://github.com/RussCoder/djvujs/issues/13

https://github.com/Rob--W/open-in-browser/issues/55

 