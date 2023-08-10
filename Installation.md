# First steps

You will need a Python interpreter and some additional packages to run the server. 
You will also need Git to download the repository (Alternatively, you can download the source as a zip file).

# Python

One option is to download and install an IDE designed to create and run Python projects.
I used PyCharm for this purpose, so the installation steps will be shown with PyCharm.
Of course you can try it directly with a Python interpreter and install the packages with pip.

# Git

Go to the project directory and start the git bash.
You can create the clone with the following gommand:

`git clone https://github.com/laszloralis/Server.git`


# Preparations with PyCharm

Start PyCharm. In the following dialogue you can create a new project.

+

You should select your project directory. After the git clone command it should be the '**Server**' directory) 

+

In the next step select '**Create from Existing Sources**'.

+

The workspace will be prepared and the result should look similar to the following image:

+


# Additional Python packages

## beautifulsoup4

- HTML scraping functionality

## websockets

- websocket communication

## requests

- HTTP requests

# Package installation

You can easily install these packages with PyCharm.
Go to the '**File**' menu and select '**Settings...**'

+

Select the '**Python Interpreter**' field just bellow the '**Project: Server**' on the left side of the dialogue and click the '+' button to install additional packages.

+

You can browse and install the required packages:

+

(You can see the installation status at the bottom of the dialogue...)

+
+


After the installation, you can close the search dialogue and click the '**OK**' button to close the '**Settings**' dialogue.

The last step is to open the '**main.py**' file in the editor and run it with the play icon:




That's it!