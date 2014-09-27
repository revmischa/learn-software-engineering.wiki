Creating software is a discipline with many facets and areas of specialization. Learning to program is a good start, but not the only thing you need to be familiar with. 

### Important Background
Read this stuff first, so you have some idea of what your code is actually *doing*. This information is not directly applicable, but is important for a solid understanding of the connection between the abstract concepts you deal with and the underlying technology you are manipulating.
* [How computers work](https://gist.github.com/746263)
* [How the internet works](How The Internet Works)
* [How a software program works](HowSoftwareWorks) - Coming soon
* [Algorithms and data structures](http://interactivepython.org/courselib/static/pythonds/index.html)
* [Getting started professionally](http://blog.pamelafox.org/2012/11/proving-your-worth-as-self-taught.html)

### Linux
You should probably be using linux for development. Most open-source software is designed for a UNIX-like environment (Linux, Mac OS X, BSD) and virtually all hosting is done on linux. Yes some people are still using windows but we're going to pretend they don't exist. 
I've set up a shared linux virtual machine you can use to play around with. It uses "vagrant" which is a system for automatically managing virtual machines. Follow these simple steps to get yourself a nice self-contained linux sandbox to play in: 
* [Get Vagrant](http://vagrantup.com) - For automatically managing VirtualBox. Runs on Mac, Windows and OSX. 
* [Get VirtualBox](https://www.virtualbox.org/wiki/Downloads) - This software lets you run a linux virtual machine alongside windows or OSX so that you don't have to replace your current OS or dual-boot. Download VirtualBox for your platform and the Oracle VM Extension Pack, and install the extension pack.
* Make a GitHub account if you don't already have one.
* [Set up git](https://help.github.com/articles/set-up-git) - The GitHub GUI client is pretty sweet.
* Clone this repo. URL is: https://github.com/revmischa/learn-software-engineering.git
* Change to the learn-software-engineering directory, which you cloned earlier.
 * On windows to get a terminal, hit windows-R and type "cmd". To change to a directory type `cd C:\path\to\learn-software-engineering`.
 * On OSX, open /Applications/Utilities/Terminal. To change to a directory type `cd ` (with the space) and drag the folder onto the terminal window to automatically insert the path, then press enter. ![Changing to a directory](http://i.imgur.com/Wk1LiU6.png?1)
* Boot up vagrant. In the learn-software-engineering directory type `vagrant up`. If you have vagrant installed  
and the repo cloned and are in the correct directory, it should boot up your virtual machine. ![Vagrant Up](http://i.imgur.com/ah53Zjw.png)
* To access your VM, type `vagrant ssh`. It should log you in and present you with a bash prompt. If it asks for a password, use "vagrant". 
 * If you're on windows you will need an SSH client -
  * You can [use PuTTY](http://stackoverflow.com/a/12789512)
  * Or the [Git command-line tools](http://git-scm.com/downloads) (not GitHub) will provide one. You must configure your environment to look for it: http://stackoverflow.com/a/13482763
* Once you're logged in to your vagrant VM, you should see the prompt: `-bash-4.1$`. Now you've got a shell open on a linux machine.
* [Learn the command-line](http://learncodethehardway.org/cli/book/cli-crash-course.html) - This is non-optional. Learn it.

### Stanford CS Course
Stanford has a fantastic free online course on youtube covering basic computer science concepts. http://www.youtube.com/course?list=EC9D558D49CA734A02  
There is seriously no good reason for you to not watch this whole thing this instant if you plan on writing code. You don't even have to leave your bedroom and you can get a better, more solid understanding of software than most professional developers. Watch the whole thing right now.

### Computing from the Bottom Up
http://www.bottomupcs.com/ - An amazing resource covering the entire underlying system of computing for beginners. Goes from the lowest-level simple pieces up to more complex, explaining each layer of abstraction. A perfect way to get a proper feel for the way computer systems are put together. Written in plain English for people that know nothing about how software works.