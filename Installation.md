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

![_1](https://github.com/laszloralis/Server/assets/77840450/2b76ded8-b468-41db-aa7c-5bbfe7db9089)

You should select your project directory. After the git clone command it should be the '**Server**' directory:

![_2](https://github.com/laszloralis/Server/assets/77840450/f211a70e-bdbe-4c84-be3c-5ec42d1ecda2)

In the next step select '**Create from Existing Sources**'.

![_3](https://github.com/laszloralis/Server/assets/77840450/c3747a54-ba54-446a-ab4f-5f939377ae2e)

The workspace will be prepared and the result should look similar to the following image:

![_4](https://github.com/laszloralis/Server/assets/77840450/f5315681-d41d-4135-b23b-338b1cfadb7f)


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

![_5](https://github.com/laszloralis/Server/assets/77840450/dde9ca7f-dc43-4b92-821a-9265252511d9)

Select the '**Python Interpreter**' field just bellow the '**Project: Server**' on the left side of the dialogue and click the '+' button to install additional packages.

![_6](https://github.com/laszloralis/Server/assets/77840450/320c341c-bcf0-49be-a06a-4671c7daac70)

You can browse and install the required packages:

![_7](https://github.com/laszloralis/Server/assets/77840450/61178226-5eaf-40c7-8e1f-f578b9c39724)

(You can see the installation status at the bottom of the dialogue...)

![_9](https://github.com/laszloralis/Server/assets/77840450/2e33c350-ff80-41f3-8091-b4af328cf5ae)
![_10](https://github.com/laszloralis/Server/assets/77840450/68f55936-5622-4b16-8fb8-49a671554cde)

After the installation, you can close the search dialogue and click the '**OK**' button to close the '**Settings**' dialogue.

The last step is to open the '**main.py**' file in the editor and run it with the play icon:

![_11](https://github.com/laszloralis/Server/assets/77840450/fb885c57-c1e7-4cdf-8320-3816524be01d)

That's it!