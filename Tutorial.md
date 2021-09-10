# Introduction

In this tutoria we'll learn:

* How to evaluate MT systems with automatic metrics (BLEU, NIST, WER, TER and Edit Distance) using [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)
* How to get post-editing effort indicators using PosEdiOn (to perform the post-editing task) and PosEdiOn-analyzer (to evaluate the results and get the indicators)

# Evaluation of MT systems with automatic metrics

To evaluate a MT system using evaluation metrics we need an evaluation set, that is, a set of source language segments with one or more reference translations. We will translate the source segments with the MT system to be evaluated and an algorithm will compare the obtained machine translation with the reference translations.

There are several programs available to get different automatic evaluation metrics. In this tutoria we will use [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval), an easy-to-use program able to provide the following metrics: BLEU, NIST, WER, TER and % Edit distance. If you want more details about these metrics, you can read pages 28 and 29 of the phD thesis of Jesús Giménez [Empirical Machine Translation and its Evauation](https://www.cs.upc.edu/~nlp/papers/gimenez08-thesis.pdf).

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
