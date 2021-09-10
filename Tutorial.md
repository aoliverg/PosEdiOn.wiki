# Introduction

In this tutoria we'll learn:

* How to evaluate MT systems with automatic metrics (BLEU, NIST, WER, TER and Edit Distance) using [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)
* How to get post-editing effort indicators using PosEdiOn (to perform the post-editing task) and PosEdiOn-analyzer (to evaluate the results and get the indicators)

# Evaluation of MT systems with automatic metrics

To evaluate a MT system using evaluation metrics we need an evaluation set, that is, a set of source language segments with one or more reference translations. We will translate the source segments with the MT system to be evaluated and an algorithm will compare the obtained machine translation with the reference translations.

There are several programs available to get different automatic evaluation metrics. In this tutoria we will use [MTUOC-eval](https://github.com/aoliverg/MTUOC-eval), an easy-to-use program able to provide the following metrics: BLEU, NIST, WER, TER and % Edit distance.

We provide the following set of files to perform the evaluation:

* To evaluate a Neural English-Spanish MT system:
   - Source segments:
   - Reference translations:
   - Machine translated segments: 