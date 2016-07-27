Linked Open Colors is a was published April Fools Day, 2011 and was created as an initiative to promote linked data. Unfortunately, links such as [these](http://linkedopencolors.appspot.com/colors/css/red) no longer work. In order to use this data as described at https://github.com/timrdf/vsr/wiki/Linked-Open-Colors, you're going to have to run the code yourself.

The code of the original project is located at https://bitbucket.org/moreways/loc and I forked it [here](https://bitbucket.org/sjeter1874/loc). 

This repository is also a clone of the code.

Since this code is from 2011, it does not work with today's versions of software.

Disclaimer: I've only tested this on Windows, I can't guarantee it will work on a different OS.

### Download
* [Python 2.7.1](https://www.python.org/download/releases/2.7.1/)
* Django 1.2
* [Python Imaging Library 1.1.7 for Python 2.7 (Windows only)](http://www.pythonware.com/products/pil/)
* [PyYAML](http://pyyaml.org/wiki/PyYAML)
* [Google App Engine 1.8.1](https://code.google.com/p/googleappengine/downloads/detail?name=GoogleAppEngine-1.8.1.msi&can=4&q=)
* [Google App Engine SDK 1.4.3](https://code.google.com/p/googleappengine/downloads/detail?name=google_appengine_prerelease_1_4_3.zip&can=4&q=)

### Set up

#### Windows
* Download Python 2.7.1 from the download links
* Make sure Python is added to your path
    * Check using `echo %PATH%` in your command line
    * If it is not present use `set PATH=%PATH%;\path\to\Python2.7.1;\path\to\Python2.7.1\Scripts;`
* Download Django 1.2
    * easily done using `pip install Django==1.2` (without quotations)
    * if that does not work, you can use `python -m pip install Django==1.2`
* Run Python Imaging Library installer (TODO: which version?)
* Run PyYAML installer
* Run `Google App Engine 1.8.1.msi`
* Go to folder Google App Engine was installed
    * path is most likely `C:\Program Files\Google`
* Delete `google_appengine` folder
* Replace with `google_appengine_prerelease_1_4_3\google_appengine` folder

Now you can run the code as instructed in the [README](https://github.com/timrdf/Linked-Open-Colors/blob/master/README.txt):
* For Google App Engine SDK, you should run:
    * `ln -s \path\to\google_appengine .google_appengine`
* Now you can launch it:
    * `python manage.py runserver`

#### MacOS

* Hoping that Python 2.7.10 works, b/c that's what I have...
* `sudo pip install Django==1.2`
* curl http://effbot.org/downloads/Imaging-1.1.7.tar.gz
    * `cd Imaging-1.1.7 && sudo python setup.py install`
    * [per](http://apple.stackexchange.com/a/240667), `sudo xcode-select --install` to overcome error:
```
In file included from _imagingtk.c:19:
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.11.sdk/usr/include/tk.h:78:11: fatal error: 
      'X11/Xlib.h' file not found
#       include <X11/Xlib.h>
```
* [per](http://pyyaml.org/wiki/PyYAML), curl http://pyyaml.org/download/pyyaml/PyYAML-3.11.tar.gz
    * `open PyYAML-3.11.tar.gz && cd PyYAML-3.11`
    * `sudo python setup.py install`
    * (skipping LibYAML bindings option)
* [Google App Engine Python SDK](https://cloud.google.com/appengine/docs/python/release-notes) 
    * [Deprecated downloads](https://code.google.com/p/googleappengine/downloads/list?q=label:Deprecated)
    * [GoogleAppEngineLauncher-1.8.1.dmg](https://code.google.com/p/googleappengine/downloads/detail?name=GoogleAppEngineLauncher-1.8.1.dmg&can=4&q=)
    * Open `GoogleAppEngineLauncher.app` (Right-click > Open on `GoogleAppEngineLauncher.app` will let you bypass the not signed warning dialog).
* Download [google_appengine_prerelease_1_4_3.zip](https://code.google.com/p/googleappengine/downloads/detail?name=google_appengine_prerelease_1_4_3.zip&can=4&q=)
    * Uncompress into `/Users/me/utilities/google-app-engine/1.4.3/google_appengine`
* Per [README](https://github.com/timrdf/Linked-Open-Colors/blob/master/README.txt#L37)
    * `git clone git@github.com:timrdf/Linked-Open-Colors.git`
    * `cd Linked-Open-Colors`
    * `ln -s /Users/me/utilities/google-app-engine/1.4.3/google_appengine  .google_appengine`

```
bash-3.2$ python manage.py runserver
WARNING:root:Could not read datastore data from /var/folders/mk/0rfxc4hs5dj4wtjm2h_cr3r40000gq/T/django_linkedopencolors.datastore
INFO:root:Connecting to SQLite database '' with file '/var/folders/mk/0rfxc4hs5dj4wtjm2h_cr3r40000gq/T/dev_appserver.rdbms'
INFO:google.appengine.tools.appengine_rpc:Server: appengine.google.com
Allow dev_appserver to check for updates on startup? (Y/n): n
dev_appserver will not check for updates on startup.  To change this setting, edit /Users/me/.appcfg_nag
WARNING:root:Could not read datastore data from /var/folders/mk/0rfxc4hs5dj4wtjm2h_cr3r40000gq/T/django_linkedopencolors.datastore
INFO:root:Connecting to SQLite database '' with file '/var/folders/mk/0rfxc4hs5dj4wtjm2h_cr3r40000gq/T/dev_appserver.rdbms'
INFO:root:Running application linkedopencolors on port 8000: http://localhost:8000
```

```
  File "/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/io.py", line 51, in <module>
    import _io
ImportError: No module named _io
```

[one](http://stackoverflow.com/questions/23176697/importerror-no-module-named-io-in-ubuntu-14-04) and [two](http://www.dangtrinh.com/2015/10/importerror-no-module-named-io-in.html) both point to virtualenv python version issue, which I've touched upon [in DataFAQs](https://github.com/timrdf/DataFAQs/wiki/SADI-Semantic-Web-Services-framework#sadi-using-sadipy-take-2) and [Prizms](https://github.com/timrdf/prizms/wiki/flod).