The XLIFF2PosEdiOn program allows for the creation of PosEdiOn projects from text files (source and rawMT files). These files should ideally be segmented with one segment per line. The program is distributed in two versions: without GUI interface (XLIFF2PosEdiOn) and with GUI interface (XLIFF2PosEdiOn-GUI).

**Version with no GUI**

This program should be used in the terminal. Using the -h option the help of the program is shown:

```
 python3 XLIFF2PosEdiOn.py -h
usage: XLIFF2PosEdiOn.py [-h] -i INPUTFILE -o PROJECT_NAME

Program to convert XLIFFs to PosEdiOn files.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILE, --in INPUTFILE
                        The input TMX file.
  -o PROJECT_NAME, --out PROJECT_NAME
                        The output TMX file.
```

Then, if the source file is source.txt and the rawMT file is rawMT.txt and we want to call the project file project.sqlite we should write:

```
python3 txt2PosEdiOn.py --source source.txt --rawMT rawMT.txt --project project.sqlite
```

**Version with GUI**

To start the version with GUI interface we can double clic over the program in the file browser o to write in the terminal:

```
python3 txt2PosEdiOn-GUI.py
```

Once started, a simple GUI interface appears:

![XLIFF2PosEdiOn-GUI](https://github.com/aoliverg/imageswiki/blob/main/XLIFF2PosEdiOn-GUI.png)

To use this version we can use the following buttons in the interface:

* Select XLIFFfile: to select the path and name of the XLIFFfile.
* GO!: to create the project