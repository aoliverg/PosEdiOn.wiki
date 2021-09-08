PosEdion and the companion programs are developed in Python version 3. The programs are distributed as Python code files and as executable files for Windows (64 bits). If you're running PosEdiOn in a 64 bits Windows systems, you don't need to install any requirements and you can directly use the Windows executable files.

To run the Pyhton programs you need to install a Python (version 3) interpreter in your system. If your are using a Linux or Mac system you probably already have a Pyhton interpreter in your system. To install a Pyhton interpreter go to [https://www.python.org/downloads/](https://www.python.org/downloads/) page and select a 3.X version of the interpreter suitable for your system and follow the installation instructions. Once we have the Python interpreter in our system we need to install some requirements, namely:

```
nltk
XlsxWriter
numpy
chronometer
jieba
pynput
pyperclip
PyYAML
```

We can install these requirements manually with the following command:

(in Windows)
```
pip install nltk XlsxWriter numpy chronometer jieba pynput pyperclip PyYAML
```

(in Linux or Mac)
```
sudo pip3 install nltk XlsxWriter numpy chronometer jieba pynput pyperclip PyYAML
```

(note: if you have only installed a version 3 of Python the command pip3 may be pip instead)

In some systems the command pip3 (or pip) may not be installed. If this is your case, use the package manager of your system to install it. In Ubuntu and some other Debian-based distributions you can install pip3 with the following command:

```
sudo apt-get install python3-pip
```

Once you have installed the interpreter and the prerequisites, you can run the Python versions of the programs:

* To run the programs with GUI interface, you can run them by double-clicking in the file browser. The programs with GUI interface are: txt2PosEdiOn-GUI.py, XLIFF2PosEdiOn-GUI.py, PosEdiOn.py, PosEdiOn-analyzer.py.

* To run the programs without GUI interface, you can run them in the Terminal (or CMD in Windows). The programs without GUI interface are: txt2PosEdiOn.py, XLIFF2PosEdiOn.py. For example:

```
python3 txt2PosEdiOn.py
```

(depending on the installed versions of Python you may need to start the command with python instead of python3)

These programs without GUI interface can be accessed with the -h parameter to get the help. For example:

```
python3 txt2PosEdiOn.py
```

and you'll get:

```
usage: txt2PosEdiOn.py [-h] --source SOURCEFILENAME [--rawMT RAWMTFILENAME] --project PROJECT_NAME

createPosEdiOnProject: a command-line program to create projects for PosEdiOn

optional arguments:
  -h, --help            show this help message and exit
  --source SOURCEFILENAME
                        The source language text file name.
  --rawMT RAWMTFILENAME
                        The raw machine translated text file.
  --project PROJECT_NAME
                        The name of the project (sqlite3 file)

```


