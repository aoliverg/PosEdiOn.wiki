# Introduction

In this tutoria we'll learn:

* How to evaluate MT systems with automatic metrics (BLEU, NIST, WER, TER and Edit Distance) using [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)
* How to get post-editing effort indicators using PosEdiOn (to perform the post-editing task) and PosEdiOn-analyzer (to evaluate the results and get the indicators)

# Evaluation of MT systems with automatic metrics

To evaluate a MT system using evaluation metrics we need an evaluation set, that is, a set of source language segments with one or more reference translations. We will translate the source segments with the MT system to be evaluated and an algorithm will compare the obtained machine translation with the reference translations.

There are several programs available to get different automatic evaluation metrics. In this tutorial we will use [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval), an easy-to-use program able to provide the following metrics: BLEU, NIST, WER, TER and % Edit distance. If you want more details about these metrics, you can read pages 28 and 29 of the phD thesis of Jesús Giménez [Empirical Machine Translation and its Evauation](https://www.cs.upc.edu/~nlp/papers/gimenez08-thesis.pdf).

We provide the following set of files to perform the evaluation:

* To evaluate a Neural English-Spanish MT system ([https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-NMT-eng-spa.zip](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-NMT-eng-spa.zip):
   - Source segments: eval.en
   - Reference translations: eval.es
   - Machine translated segments: eval.en-Marian.es
* To evaluate a Statistical English-Spanish MT system ([https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-SMT-eng-spa.zip](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-SMT-eng-spa.zip):
   - Source segments: eval.en
   - Reference translations: eval.es
   - Machine translated segments: eval.en-Moses.es
* To evaluate a Neural English-French MT system ([https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-NMT-eng-fra.zip](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/evaluation-NMT-eng-fra.zip):
   - Source segments: eval.en
   - Reference translations: eval.fr
   - Machine translated segments: eval.en-Marian.fr

If you want to evaluate your own system you need a set of segments in the source languages with their corresponding reference translations to the target language. These segments should not be present in the training corpus of the MT system. Then, you need to translate the source segments with the MT system to be evaluated.

Download MTUOC-Eval from [Github](https://github.com/aoliverg/MTUOC-eval) and read the prerequisites and how to run it in the [wiki](https://github.com/aoliverg/MTUOC-eval/wiki/MTUOC-eval) 

# Post-editing a PosEdiOn project

In this part of the tutorial we will learn to use PosEdiOn to post-edit a project. The project are already created and at the end of the tutorial we will learn to create PosEdiOn projects. Download PosEdion from [Github](https://github.com/aoliverg/PosEdiOn).

PosEdiOn projects contain all the required files and also the PosEdiOn program (both as Python file and as Windows executable). You can choose one of the following projects to do the tutorial:

* English-Spanish Neural MT: [project-NMT-eng-spa.zip](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/project-NMT-eng-spa.zip)
* English-Spanish Statistical MT: [project-SMT-eng-spa.zip] (https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/project-SMT-eng-spa.zip)
* English-French Neural MT: [project-NMT-eng-fra.zip](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/project-NMT-eng-fra.zip)

You can choose one of these projects, download and uncompress it. A folder with the required files will be created. Then, access the folder and run PosEdiOn by double-clicking it (to the .py or .exe file). The following inferface will appear:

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

You can use copy (**Ctrl+c**), cut (**Ctrl+x**) and paste (**Ctrl+v**) operations.

The post-edition task can be stoped at any time closing the PosEdiOn program and restarted reopening the program again.

# Analyzing the results with PosEdiOn-analyzer

In this part of the tutorial we will learn to use PosEdiOn-analyzer to analyze a post-edition process performed with PosEdion. You can use the projecte you have post-edited in the previous section of the tutorial. If you don't have any post-edited project you can use this [one](https://github.com/aoliverg/PosEdiOn/blob/master/tutorial/project-NMT-eng-spa-postedited.zip). Download PosEdion-analyzer from [Github](https://github.com/aoliverg/PosEdiOn). Double click in the PosEdion-analyzer program and the following interface will appear:

![](https://github.com/aoliverg/imageswiki/blob/main/PosEdion-analizer-1.PNG)

To get the analysis we have to:

* Select the project file (the .sqlite database inside the project's folder) using the **Open project file** button.
* Select the path and name of the file that will contain the results with the **Results file** button. You don't need to indicate the extension of the file. Two files will be generated (an MS Excel xlsx file and a tabulated text file) containing the results.
* Select the tokenizer for the target language in the **Tokenizer** list.
* Press the **Analyze** button.

Once the analysis is finished you can go to the **Results** tab to see the results:

![](https://github.com/aoliverg/imageswiki/blob/main/PosEdion-analizer-3.PNG)

The results can be copied to the clipboard using the **Copy to clipboard** button. Here we can observe an example of the full results.

```
TOTAL EVALUATED SEGMENT PAIRS:10
EQUAL SEGMENTS: 3 OF 10 SEGMENTS - 30.0 %
EQUAL TOKENS: 42 OF 243 TOKENS - 17.28 %
TOTAL TIME: 0:04:46 NORM TIME: 1.18 per token
TOTAL KEYSTROKES: 428 NORM KEYSTROKES: 1.76 per token
TOTAL MOUSE ACTIONS: 5 NORM MOUSE ACTIONS: 0.02 per token
INSERTIONS:123
DELETIONS: 37
SUBSTITUTIONS: 0
REORDERING: 0
KSR:     0.3097
MAR:     0.0215
KSRM:    0.3312
BLEU:    0.8
NIST:    6.9
TER:     0.9
WER:     0.15
%EdDist: 8.83

PRUNED VALUES: 
mean time: 1.2 per token
st. dev. time: 0.57 per token
KSR:     0.3097
MAR:     0.0215
KSRM:    0.3312
INSERTIONS:123
DELETIONS: 37
SUBSTITUTIONS: 0
REORDERING: 0
KSR:     0.3097
MAR:     0.0215
KSRM:    0.3312
BLEU:    0.8
NIST:    6.9
TER:     0.9
WER:     0.15
%EdDist: 8.83
```

The program also generates an MS Excel (.xlsx) file with two tabs. In the **All** tab we can observe the global results for all segments:

![](https://github.com/aoliverg/imageswiki/blob/main/PosEdion-analizer-excel-1.PNG)

In the **Detailed** tab we can observe the results for each segment:

![](https://github.com/aoliverg/imageswiki/blob/main/PosEdion-analizer-excel-2.PNG)

The detailed results are also saved in a tab delimited text file.

# Creation of PosEdiOn projects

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

The project files can be created from text files or from XLIFF files. In this tutorial we will use text files and the following files are provided:

* [source-eng.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/target-spa.txt): the English source file.
* [target-spa.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/target-spa.txt): the Spanish published translation. You don't need this file for project creation.
* [target-fra.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/target-fra.txt): the French published translation. You don't need this file for project creation.
* [rawMT-NMT-spa.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/rawMT-NMT-spa.txt): the Spanish machine translated text using a neural system.
* [rawMT-SMT-spa.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/rawMT-SMT-spa.txt): the Spanish machine translated text using a statistical system.
* [rawMT-NMT-fra.txt](https://raw.githubusercontent.com/aoliverg/PosEdiOn/master/tutorial/rawMT-NMT-fra.txt): the French machine translated text using a neural system.

To create the projects follow the [instructions of the txt2PosEdiOn program](https://github.com/aoliverg/PosEdiOn/wiki/txt2PosEdion).