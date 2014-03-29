[CSVkit](http://csvkit.readthedocs.org/) is a suite of utilities written in 
[Python](http://en.wikipedia.org/wiki/Python_%28programming_language%29). It is available as a Python module, which means we can use one of Python's module installers to install it on your computer. OSX ships with easy_install by default, but [like a lot of people](http://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install), I prefer `pip`. In class, I had everyone check to see if pip was installed and it turned out that for almost all of us, it wasn't. 

As it turns out, OSX ships with `easy_install`. This isn't a python class or a programming class, it's a data class and all I really want is to walk you all through how you might dig in to a monster CSV file with some command line tools. For that, it really doesn't matter *how* you install CSVkit as long as you install it. 

So here are some good options:

1. Use `sudo easy_install csvkit` to install CSVkit. Then [read a bit](http://csvkit.readthedocs.org/) about what it does. If you secretly think you'll never touch the terminal again after this semester, this is your best route. 

1. Install [Homebrew](http://brew.sh/). Then do `pip install csvkit` at the command line. If you get an error that suggests you don't have permission to install it, try `sudo pip install csvkit` to install with root privileges. Try `man sudo` if you want to understand what the command does. If you want to explore more programming, this is probably your best option. 

2. Alternatively, you can install `pip` with `easy_install` (using `sudo easy_install pip`) and then install CSVkit with `sudo pip install csvkit`. Choosing this option won't mean you can't install Homebrew later. 

4. If you don't have admin privileges on your computer you'll have a hard time following the instructions that come with most software. You can still install Python modules and plenty else without admin privileges. You just need to follow a few instructions. Your first step is to [tell Python where to install packages](http://peak.telecommunity.com/DevCenter/EasyInstall#mac-os-x-user-installation) so it doesn't try to put them in a system directory. In a text editor (like TextWrangler), create a new file with the following contents:

 These:

    `[install]`
    install_lib = ~/Library/Python/$py_version_short/site-packages
    install_scripts = ~/Library/Python/bin
 
Save it in your home directory with the name `.pydistutils.cfg` (the dot at the beginning matters). If you already have a file called `.pydistutils.cfg`, edit it and add those lines to it. You can confirm that you put it in the right place by doing `cat ~/.pydistutils.cfg` -- that should spit back exactly what you put into the file. If it says file not found, you didn't put it in your home directory. 

Next you're going to make the directories that you just told Python to use, by running each of the commands below. 

    mkdir -p Library/Python/2.7/site-packages
    mkdir -p Library/Python/bin

Then do `easy_install csvkit` and you should be able to install it just fine. You'll still have a hard time running it, however. You'll need to create another text file, this time called `.bashrc` (again, if it already exists, just add to it). In that file you're going to put:

    PATH=$PATH:~/Library/Python/bin/
    export PATH

And then at the terminal, type `source .bashrc` -- then (Finally!) try running `which csvcut` and you should see that it is installed at `User/{your name}/Library/Python/bin` 

Notes for me to work in later at: http://apple.stackexchange.com/questions/119711/why-mac-os-x-dont-source-bashrc