This explanation assumes basic knowledge of git, python, and installation
procedures. You will need `python3.6` or higher installed on your system. The
current version of python can be viewed by typing `python3 -V` into a shell.

### Linux

**This guide will assume that you are using the aptitude package manager.
Substitute it with your package manager of choice if you prefer a different
one.**

Instead of installing python for the entire system and spending an hour
compiling it, we will install it via pyenv. Installation via pyenv still
requires installing python dependencies, which can be installed with the
following command:

```bash
sudo apt install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev \
   libsqlite3-dev llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev
```

### Windows

Install WSL (https://github.com/pyenv/pyenv/issues/62)

Follow the Linux proceedure above

### macOS

You will need the brew package manager, also known as homebrew. It can be
installed with the following command:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Afterwards, you can install the required programs for setting smoked-salmon up
with the following command:

```bash
brew install python3-pip pyenv
```

## Dependencies

Once the required version of python is installed, you must install the
dependencies that the project relies on. There are two sets of dependencies;
external dependencies and python dependencies. The system dependencies will be
covered first; the python dependencies after.

### System Dependencies

Chances are you already have several of these programs installed on your computer.
They are required to either run, update, or install salmon.

If you are running windows, you will need Windows Subsystem for Linux installed,
since this script is not currently supported on Windows. After installing that, open
a bash shell and install the dependencies per the Linux command below.

The command to install the required dependencies is:

```bash
# Linux (apt package manager)
$ sudo apt install sox flac mp3val git wget curl python3-pip

# macOS
brew install sox flac mp3val git wget curl nano
```

The first portion of the dependencies (sox to mp3val) are required for
running the script. They are used to manipulate files, generate images, view
images, and edit tags. The final dependencies are used to install and update
the script, or are otherwise dependencies you should have anyways (I don't know
what wget and curl are exactly used for here).

### Python Dependencies

Python dependencies are installed via the pip package manager.

The following commands will install smoked-salmon to `~/.smoked-salmon` and install
the python dependencies and finalize the technical portion of the setup.

```bash
git clone https://github.com/ligh7s/smoked-salmon ~/.smoked-salmon
cd ~/.smoked-salmon
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.py.txt config.py
# Edit config.py with the text editor of your choice.
# Text editors are covered in the text editor section below.
python3 run.py migrate
```

## Aliasing

### Linux / MacOS / WSL

Instead of navigating to the directory of the project, activating pipenv or the
virtualenv, and running `./run.py` whenever you want to upload something from
salmon, you can create a shell alias that lets you run salmon from any
directory with a simple and short command.

Aliases are commands that let you turn a long command into a short one. After
one is made, running the short command will expand into the longer one.

Mine, for example, is:

```bash
alias ss='/home/lights/.smoked-salmon/.venv/bin/python3 ~/.smoked-salmon/run.py'
```

There are two parts to this alias:

- The python binary - this is the long path ending with `bin/python`
- The salmon executable script - this is the short path ending with `run.py`

If you installed the dependencies with pipenv, you will need to find the
directory of the python3 executable corresponding to that virtualenv. To find
it, activate your virtualenv with `pipenv shell` (ran in the `smoked-salmon`
directory). Then type `which python3`, which prints the full path of the
python3 executable of the virtualenv. When we put that binary at the front
of our alias, we are telling the computer to run the script with the version
of python installed to the virtualenv, with all the installed dependencies,
instead of our system version of python.

If you did not install the dependencies with pipenv or in a virtualenv, you can
omit the python binary entirely from the alias, and only add the salmon
executable script, for example:

```bash
alias ss='~/.smoked-salmon/run.py'
```

Following the `alias <alias>='<command>'` format, append it to the bottom of
your shell's rc file, typically `.bashrc` if you are using Linux, `.bash_profile`
on MacOS, or `.zshrc` if you have switched to ZSH shell. This will cause
the alias command to be run at the start of every new shell.

You can then call salmon with the alias you set from any directory, without
the virtualenv open.

## Server Setups

Due to the graphical nature of some parts of the script, some flags need to be
set when remoting into a server. If you intend to utilize the web server to view
spectrals et al., read the [Webserver article here](Functions/webserver).

If you wish to use native graphical programs like `feh` and `puddletag`, you should make
sure that the remote server supports X11 Forwarding. It is a sshd configuration
option, and many resources online can guide you on enabling it. Your ssh
command should then include a `-X` flag to indicate that you wish to forward X11.
