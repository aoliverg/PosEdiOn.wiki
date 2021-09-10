This program allows the analysis of the results of a completed PosEdiOn project. It can read all the registered actions information and calculate several metrics related with post-edition effort. We can start the program double-clicking on it on the file browser or start it from the terminal. Once started the following interface appears:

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