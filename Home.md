# Welcome to the dmgr wiki!

## Installation
You just have to run the python script 'install.py' in the zip you downloaded.

## Usage
The --help command explains dmgr very accurate. Here it is:

Usage:

`	dmgr [OPTION] [SOURCE] [DESTINATION]`

`OPTIONS			MEANING`

`-h --help		Displays this help text.`

`-v --version		Displays the Version of dmgr`

`-c --copy		Copies the Source File to the given`
			`Destination.`

`-x --cut		Moves the Source File to the Destination.`

`-d --delete		Deletes the Source File.`

`-i --install		Installs the given file. Only .deb and`
			`.rpm files are accepted.`

`-f --free		Displays the available space of the given`
			`partition.`

`-p --partition		Displays the partition name in that the`
			`file or directory is.`

`-s --size		Displays the size of a given file or directory.`

Note that every Option also displays the default way to do the action.
For example: the -c option displays 'mv source destination'.
Also the -i option only accepts .deb and .rpm files till now.

## Not working options
The -i -f and -p option sadly don't work till now. But I'll do what I can to finish it as soon as possible.
Probably the -i is able to install more than just these two files in the near future.
