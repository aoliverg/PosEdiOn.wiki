The txt2PosEdion program allows for the creation of PosEdiOn projects from text files (source and rawMT files). These files should ideally be segmented with one segment per line. The program is distributed in two versions: without GUI interface (txt2Posedion) and with GUI interface (txt2PosEdiOn-GUI).

**Version with no GUI**

This program should be used in the terminal. Using the -h option the help of the program is shown:

```
python3 txt2PosEdiOn.py -h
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

Then, if the source file is source.txt and the rawMT file is rawMT.txt and we want to call the project file project.sqlite we should write:

```
python3 txt2PosEdiOn.py --source source.txt --rawMT rawMT.txt --project project.sqlite
```

If you want to create a translation project (a project with no raw MT text) state only the source in the command:

```
python3 txt2PosEdiOn.py --source source.txt --rawMT rawMT.txt --project project.sqlite
```


**Version with GUI**

To start the version with GUI interface we can double clic over the program in the file browser o to write in the terminal:

```
python3 txt2PosEdiOn-GUI.py
```

Once started, a simple GUI interface appears:

![txt2PosEdiOn-GUI](https://github.com/aoliverg/imageswiki/blob/main/txt2PosEdiOn-GUI.png)

To use this version we can use the following buttons in the interface:

* Select source file: to select the path and name of the source file.
* Select rawMT file: to select the path and name of the machine translated file.
* Select PosEdiOn file: to select the path and name of the project file. 
* Clear: to clear all the selections.
* GO!: to create the project

If you want to create a translation project (a project with no raw MT text) keep the raw MT selection clear. If there is already a selection, use the **Clear** button to erase all of them.