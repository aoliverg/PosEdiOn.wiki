# Introduction

PosEdiOn is a simple editor for post-edition tasks where the source segment and the raw machine translated text are shown. The user can edit the raw machine translated text and all keyboard and mouse actions are stored in a database (the project file). Tranlation projects, where the raw MT text is empty are also allowed.

# Instructions for posteditors

PosEdiOn projects are zipped folders that contain all the required files and also the PosEdiOn program (both as Python file and as Windows executable). When the user recieves the project he should unzip it and access the folder that is created an start PosEdiOn by double-clicking it (to the .py or .exe file). The following inferface will appear:

![](https://github.com/aoliverg/imageswiki/blob/main/PosEdiOn-1.PNG)

The lower toolbar includes the following elements (from left to right):

* **Chronometer**: Indicates the time spent post-editing the whole document. It can be removed using the configuration file.
* **1/10**: States the segment number you are in out of the total number of segments in the document.
* **Restart/Pause**: This button is used to pause the post-editing chronometer. Users need to press this button if they want to stop post-editing and need to press it when they are ready to restart the task.
* You can click in **ACCEPT** to accept the current segment and move to the next one. You can also move throughout the segments using the Arrows buttons (**<<** and **>>**).
* **Go to**: You can introduce the number of the segment you want to  move to.

Each unit is translated/edited one at a time and navigation through the different segments of the document can be achieved in several ways:

* Once the translator has finished post-editing a segment, he needs to validate it using the **ACCEPT** button or the **Ctrl+Enter** keys. When this is done, the tool marks the segment as validated and moves automatically to the next segment. 
* To move to the next segment without validating it the user can use the **>>** button or **Ctrl+N**.
* To move to the previous segment without validating it the user can use the **<<** button or **Ctrl+P**.
* Using the **GO TO** box, where you can write the number of the segment you want to move to.

Once a segment is accepted, its background turns green. The user can mark a segment as validated (green) using **Ctrl+g**; or he can change the state to undone (white background) using **Ctrl+w**. Segments can also be marked as red (**Ctrl+r**) to indicate a problematic status. Red segments can be reached directly using **Ctrl+s**.

It is very important to use the **PAUSE** button each time we pause the postedition to avoid counting this time. When the button PAUSE is clicked, it changes to **RESTART**. When restarting the post-edition task, don't forget to click the RESTART button.

PosEdiOn registers all the keys and mouse click when the application is in focus. When it looses the focus, any activity is registered.

The editor can work in Insert or Overwrite mode. The behaviour can be changed using the corrsponding key in the keyboard. When the editor is in Insert mode the cursor links in black colour and the characters are inserted in the editor; when it is in Overwrite mode, the cursor links in red colour and the new characters delete the existing characters in the editor.

Copy (**Ctrl+c**), cut (**Ctrl+x**) and paste (**Ctrl+v**) operations are allowed in PosEdiOn.

The post-edition task can be stopped at any time closing the PosEdiOn program and restarted reopening the program again.

# Instructions for project creation and distribution

PosEdiOn projects are folders with the following files:

* The PosEdiOn program (.py and/or .exe versions). Please, keep in mind that if you want to send the projects by emails the inclusion of .exe files may be problematic, as they may be blocked by the email service.
* The config.yaml file for PosEdiOn
* The project file (a .sqlite file)

## Editing the config.yaml file

The config.yaml file contais all the configurations. It can be edited with any text editor.

```
Project:
    file: project-NMT-eng-spa.sqlite
    
Languages:
    source: eng
    target: spa

Size:
    height: 10
    width: 80
    
Behaviour:
    allowEditSL: True

Font:
    font: courier 12

Chronometer:
    status: show
    #possible values: show / hide
```
The meaning of the parameters are the following:

* Project - file: the name of the projecte (sqlite file) to work with
* Languages - source: the source language
* Languages - target: the target language
* Size - height: the heigh size of the interface
* Size - width: the width size of the interface
* Behaviour - allowEditSL: whether to allow to edit the source segment
* Font - font: the font and size
* Chronometer - status: wether to show or hide the chronometer

## Creation of the project file

The project files can be created from text files or from XLIFF files. To create the project file from text files follow the [instructions of the txt2PosEdiOn program](https://github.com/aoliverg/PosEdiOn/wiki/txt2PosEdion). To create the project file from XLIFF files follow the [instructions of the XLIFF2PosEdiOn program](https://github.com/aoliverg/PosEdiOn/wiki/XLIFF2PosEdion). 